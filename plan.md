# Implementation Plan: Lazy Parsing with Lightweight Syntax-Check Mode

## Executive Summary
This document outlines the architecture for achieving V8/JSC-level parsing performance in LibJS by implementing a "Zero-Allocation Recursive Descent" lazy parser. The primary goal is to eliminate heap allocations (`Box`, `Rc`, `Vec`) for unexecuted function bodies while maintaining strict ECMAScript grammar validation and scope analysis.

This plan adheres strictly to the Ladybird codebase's "Gold Standard" contribution guidelines: **Explicit control flow over clever abstractions, and highly mechanical, single-responsibility commits.**

## Phase 1: The "Ghost AST" (Eliminating `Box` Allocations)

### 1.1. AST Modifications (`Libraries/LibJS/Rust/src/ast.rs`)
Add a zero-allocation `Deferred` variant to the core AST enums. We use a categorization enum `LhsKind` to allow the parser to validate assignments without needing the original node or name.

**Implementation:**
```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum LhsKind {
    Valid,               // MemberExpression (a.b), typical Identifiers (x)
    ValidEvalOrArguments,// Specific Identifiers 'eval' and 'arguments'
    Invalid,             // BinaryExpression (1 + 1), Literals, Unary
    Call,                // CallExpression (foo())
}

pub enum ExpressionKind {
    // ...
    // Section: Deferred parsing
    Deferred(LhsKind),
}

pub enum StatementKind {
    // ...
    // Section: Deferred parsing
    Deferred,
}
```

### 1.2. Parser State (`Libraries/LibJS/Rust/src/parser.rs`)
Add `defer_ast_allocations: bool` to the `ParserFlags` struct. Place it at the top, immediately after `strict_mode`, to signal its importance as a major parser mode.

### 1.3. Integration: `is_simple_assignment_target` (`Libraries/LibJS/Rust/src/parser.rs`)
Update the validator to use a **Nested Match**. This ensures that during lazy parsing (where 100% of nodes are `Deferred`), the CPU hits the "Fast Path" immediately without checking real AST variants. Use **Match Guards** (`if ... => true`) to remain idiomatic.

```rust
pub(crate) fn is_simple_assignment_target(...) {
    match &expression.inner {
        // 1. THE LAZY FAST PATH
        ExpressionKind::Deferred(kind) => match kind {
            LhsKind::Valid | LhsKind::ValidEvalOrArguments => true,
            LhsKind::Call if allow_call_expression && !strict_mode => true,
            _ => false,
        },
        
        // 2. THE EAGER PATH (Real nodes)
        ExpressionKind::Identifier(_) | ExpressionKind::Member(_) => true,
        ExpressionKind::Call(_) if allow_call_expression && !strict_mode => true,
        _ => false,
    }
}
```

### 1.4. The "Below the Line" Short-Circuit Pattern (POC Hit List)
To eliminate `Box` and `Vec` allocations during lazy parsing, we must insert explicit early returns *after* syntax validation but *before* AST construction. This is the only way to avoid the "Rust Evaluation Order Trap."

Here is an in-depth guide to exactly how the top 5 hotspots in `expressions.rs` should be modified.

#### 1.4.1. `parse_secondary_expression` (Hotspot #1: 3.18%)
**Target:** Binary, Logical, Assignment, Member, Call expressions.
**Concept:** The parser must still recursively call `self.parse_expression` to validate the right-hand side, but it skips boxing the result into `BinaryExprData`.

**Example: Binary Operator Arm**
```rust
// Before:
TokenType::Plus | TokenType::Minus | TokenType::Asterisk | /* ... */ => {
    let op = token_to_binary_op(tt);
    self.consume();
    let rhs = self.parse_expression(min_precedence, Self::operator_associativity(tt), forbidden);
    
    (
        self.expression(
            start,
            ExpressionKind::Binary(Box::new(BinaryExprData {
                op,
                lhs: Box::new(lhs),
                rhs: Box::new(rhs),
            })),
        ),
        ForbiddenTokens::none(),
    )
}

// After:
TokenType::Plus | TokenType::Minus | TokenType::Asterisk | /* ... */ => {
    let op = token_to_binary_op(tt);
    self.consume();
    
    // 1. Validate Syntax (Eager)
    let rhs = self.parse_expression(min_precedence, Self::operator_associativity(tt), forbidden);
    
    // 2. Short-Circuit (Lazy)
    if self.flags.defer_ast_allocations {
        return (
            self.expression(start, ExpressionKind::Deferred(LhsKind::Invalid)),
            ForbiddenTokens::none(),
        );
    }
    
    // 3. Allocate (Eager only)
    (
        self.expression(
            start,
            ExpressionKind::Binary(Box::new(BinaryExprData {
                op,
                lhs: Box::new(lhs),
                rhs: Box::new(rhs),
            })),
        ),
        ForbiddenTokens::none(),
    )
}
```

#### 1.4.2. `try_parse_arrow_function_expression` (Hotspot #2: 2.60%)
**Target:** Anonymous and Async Arrows.
**Concept:** Arrow functions often fail speculatively. Bypassing `FunctionData` allocation here drastically reduces allocator churn during backtracking.

```rust
// After parameters and body are successfully parsed:
// ... 
let body = self.statement(
    body_start,
    StatementKind::FunctionBody { scope, in_strict_mode: body_is_strict },
);

// Short-Circuit (Lazy)
if self.flags.defer_ast_allocations {
    return Some(self.expression(start, ExpressionKind::Deferred(LhsKind::Invalid)));
}

// Allocate (Eager only)
let function_id = self.function_table.insert(FunctionData {
    name: None,
    source_text_start: start.offset,
    source_text_end: self.source_text_end_offset(),
    body: Box::new(body),
    parameters: parsed.parameters,
    // ...
});

Some(self.expression(start, ExpressionKind::Function(function_id)))
```

#### 1.4.3. `parse_tagged_template_literals` (Hotspot #3: 1.72%)
**Target:** `` tag`template` ``
**Concept:** We iterate through multiple tags, replacing the `TaggedTemplateData` box with a `Deferred` assignment on each loop iteration.

```rust
// Inside parse_tagged_template_literals
while self.match_token(TokenType::TemplateLiteralStart) {
    // 1. Validate Syntax
    let template = self.parse_template_literal(true);
    
    // 2. Short-Circuit
    if self.flags.defer_ast_allocations {
        expression = self.expression(tag_start, ExpressionKind::Deferred(LhsKind::Invalid));
        continue;
    }
    
    // 3. Allocate
    expression = self.expression(
        tag_start,
        ExpressionKind::TaggedTemplateLiteral(Box::new(TaggedTemplateData {
            tag: Box::new(expression),
            template_literal: Box::new(template),
        })),
    );
}
return expression;
```

#### 1.4.4. `parse_object_expression` & `parse_array_expression` (Hotspot #4 & #5)
**Target:** `{}`, `[]`
**Concept:** We must still run the loop to parse each property or element (this checks for early errors and scopes), but we do not push them into a `Vec` if we are in lazy mode.

**Example: `parse_object_expression`**
```rust
// Before:
let mut properties = Vec::new();
// ...
while !self.match_token(TokenType::CurlyClose) && !self.done() {
    if self.match_token(TokenType::TripleDot) {
        // ... parse assignment ...
        properties.push(ObjectProperty { /* ... */ });
    } else {
        let property = self.parse_object_property(start);
        // ... proto validation ...
        properties.push(property);
    }
    // ... comma matching ...
}
self.consume_token(TokenType::CurlyClose);
self.expression(start, ExpressionKind::Object(Box::new(properties)))

// After:
let mut properties = Vec::new();
// ...
while !self.match_token(TokenType::CurlyClose) && !self.done() {
    if self.match_token(TokenType::TripleDot) {
        self.consume();
        let expression = self.parse_assignment_expression();
        if !self.flags.defer_ast_allocations {
            properties.push(ObjectProperty { /* ... */ });
        }
    } else {
        let property = self.parse_object_property(start);
        // ... proto validation MUST still run ...
        if !self.flags.defer_ast_allocations {
            properties.push(property);
        }
    }
    // ... comma matching ...
}
self.consume_token(TokenType::CurlyClose);

if self.flags.defer_ast_allocations {
    return self.expression(start, ExpressionKind::Deferred(LhsKind::Invalid));
}

self.expression(start, ExpressionKind::Object(Box::new(properties)))
```

### 1.5. Bytecode Generator Guards (`Libraries/LibJS/Rust/src/bytecode/codegen.rs`)
Since the Bytecode Generator walks the AST to emit instructions, it must be told that `Deferred` nodes are "impossible" to reach. Rust's exhaustiveness checker will force you to add these match arms.

**File: `codegen.rs`**
*   **In `generate_expression_inner`**:
    ```rust
    ExpressionKind::Deferred(_) => unreachable!("Deferred expression reached codegen - this is a parser bug"),
    ```
*   **In `generate_statement`**:
    ```rust
    StatementKind::Deferred => unreachable!("Deferred statement reached codegen - this is a parser bug"),
    ```

## Phase 2: Total Rc Avoidance (Scope Collector)

### 2.1. Nameless Registration (`Libraries/LibJS/Rust/src/scope_collector.rs`)
Implement `register_lazy_identifier(&mut self, name: SharedUtf16String)` which pushes an empty `Vec` to skip `Rc<Identifier>` allocations.

### 2.2. Parser Integration (`Libraries/LibJS/Rust/src/parser/expressions.rs`)
In `parse_primary_expression` (for identifier tokens), if `defer_ast_allocations` is true:
1. Extract the name from the token.
2. Call `register_lazy_identifier(name)`.
3. Return `ExpressionKind::Deferred(LhsKind::Valid)` (or `ValidEvalOrArguments` for 'eval'/'arguments').

## Phase 3: IIFE Detection (Avoiding the Double-Parse Penalty)

### 3.1. Stateful Token Tracking (`Libraries/LibJS/Rust/src/parser.rs`)
Update `Parser::consume()` to track `last_consumed_token_type: TokenType`.

### 3.2. Predictive Heuristics & Eager Force
In `parse_function_expression`, if `last_consumed_token_type` indicates a likely IIFE (`(`, `!`, `~`, etc.), set `defer_ast_allocations = false` temporarily to force a real AST build in a single pass.

## Phase 4: Integration in `parse_function_body`
Update `parse_function_body` to set `self.flags.defer_ast_allocations = true` (if not already disabled by the IIFE check) before executing the `parse_statement_list` loop.

## Phase 5: The "Gold Standard" Commit Strategy

### Commit Pipeline Checklist:

**Plumbing & Setup:**
- [ ] `LibJS: Add LhsKind and Deferred variants to AST enums`
- [ ] `LibJS: Add defer_ast_allocations flag to ParserFlags`
- [ ] `LibJS: Update is_simple_assignment_target for Deferred variants`
- [ ] `LibJS: Add unreachable match arms for Deferred in Bytecode Generator`

**Scope Collector & IIFE:**
- [ ] `LibJS: Add register_lazy_identifier to ScopeCollector`
- [ ] `LibJS: Add last_consumed_token_type for IIFE heuristics`
- [ ] `LibJS: Toggle defer_ast_allocations in parse_function_body`

**Mechanical AST Migrations (The Top 5 Hotspots):**
*Focus exclusively on `expressions.rs` for the POC. Do not migrate statements yet.*
- [ ] `LibJS: Lazy parse secondary expressions (Binary, Member, Call, Assignment)`
- [ ] `LibJS: Lazy parse Arrow Functions`
- [ ] `LibJS: Lazy parse Tagged Templates`
- [ ] `LibJS: Lazy parse Object Expressions`
- [ ] `LibJS: Lazy parse Array Expressions`

## Phase 6: Current State & Future Historian Tasks

### Current Repository State (as of POC Pass 1)
We have successfully implemented the "Ghost AST" infrastructure and migrated the most critical expression hotspots. The repository is currently organized into the following `jj` revisions:

1.  **Infrastructure (`nuqomqmk`)**: AST `Deferred` variants, `LhsKind` categorization, and `unreachable!` guards.
2.  **Validation (`yulvqplr`)**: Nested match logic for `is_simple_assignment_target`.
3.  **Expression Migration (`ruuxqnkt`)**: All expression short-circuits (Binary, Member, Call, Assignment, etc.).

### Remaining Implementation Tasks
To reach a fully functional state, the following must be completed:
- **Phase 2 (Scope Collector)**: Implement `register_lazy_identifier` to prevent variable resolution failures in outer scopes.
- **Phase 3 (IIFE Detection)**: Implement stateful token tracking and predictive heuristics to avoid the "Double-Parse Penalty."
- **Phase 4 (The Trigger)**: Flip the `defer_ast_allocations` switch in `parse_function_body`.

### Retroactive Historian Tasks
Once the logic is complete and verified, we must "sculpt" the history to reach the Ladybird Gold Standard:
1.  **Vertical Slicing**: Split the bulk expression commit (`ruuxqnkt`) into individual, variant-based commits (e.g., `LibJS: Lazy parse ExpressionKind::Binary`).
2.  **Commit Message Review**: Manually rewrite all placeholder "TODO/WIP" commit messages into expressive, technical descriptions following the `CONTRIBUTING.md` guidelines.
3.  **Incremental Verification**: Use `jj edit` or `git checkout` to step through every commit and run `cargo check` to ensure the project builds at every point in history.
4.  **Final Benchmark**: Produce the definitive "Before vs. After" `perf` numbers to include in the final PR description.

I am currently trying to handle this issue: 
```
LibJS: Improve parser performance #8582
Open
@jdahlin
Description
jdahlin
opened last month · edited by jdahlin
Contributor

Let's improve the parser (and lexer) in libjs!

Compared to V8, JSC and SpiderMonkey we have a significant gap in both parsing speed and memory usage.

Benchmark file: 8 MB JS bundle from instagram.com (36K functions). All numbers on Apple MacBook Pro M1.
Yes this is a bit silly, but the this will help normal websites, especially the ones that are not hyper-optimized and contain significant amount of unused javascript code.

The north star is JSC, which can parse the same file in 10ms using under 40 MB peak RSS.

Before this work started, peak memory was ~1 GB.

    FunctionTable: sparse Vec → HashMap LibJS: Replace FunctionTable sparse Vec with HashMap #8418
    Box large AST enum variants LibJS: Box AST variants #8581
    String interning for identifiers
    Lazy parsing with lightweight syntax-check mode
    Arena allocator for AST nodes
    Investigate faster hashing for compiler internals
    Background parsing of deferred functions
    Detect and eagerly compile IIFEs to avoid wasted preparse
    Reduce Rust→C++ FFI overhead

Activity
jdahlin
jdahlin commented 2 weeks ago
jdahlin
2 weeks ago
ContributorAuthor

Mimalloc #8752 helps a bit here too.
ju-klein
ju-klein commented 3 days ago
ju-klein
3 days ago · edited by ju-klein

Hi Hejsan @jdahlin! I would like to help with this.
Would you be open to me working on the String Interning? Would be my first contribution to Ladybird, so I might take a little longer than you would and I might ask questions and/or need a little help/guidance. But I know in principle what String Interning is supposed to do: Prevent us from having to use string comparisons (O(n)) and get a faster lookup time.
(I took Compiler Construction, so I am not completely oblivious!)
LibJS: Improve parser performance · Issue #8582 · LadybirdBrowser/ladybird
```

My current primary concerns are using the unadded (and they should stay unadded) files in i think its js-bundles or insta-bundles, and getting parsing control,then once i get a good control, i want to make sure that I have a good understanding on what exactly is slowing things down.

### Things to know about the user
I studied computational linguistics, and I have a fairly robust knowledge of parsers, etc. I have a fairly good understanding of most computer science topics. However, in terms of tooling, especially for systems language debugging building, etc, my knowledge is deficiient. Additionally, while I have built several small projects in rust, it is still quite new to me. I understand the syntax, but best practices etc are complex. 

I have effetcively no experience with c or cpp. Make sure to guide me with information from the docs. Also, please try to ground all information with citations from the code, docs, or github issues. You are here to help the user contribute. you will be doing very little to no actual file writing, probbaly mostly just tool calling.

The user is trying to become a contributor, add to their systems skills, and improve their career propsects. but above all, gainging knowledge and skills are more valued than results. 

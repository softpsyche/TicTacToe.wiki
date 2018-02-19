> In my life as an architect, I find that the single thing which inhibits young professionals, new students most severely, is their acceptance of standards that are too low. If I ask a student whether her design is as good as Chartres, she often smiles tolerantly at me as if to say, "Of course not, that isn't what I am trying to do...I could never do that." Then, I express my disagreement, and tell her: "That standard must be our standard. If you are going to be a builder, no other standard is worthwhile." 
--Christopher Alexander, May 1996 in (Patterns of Software, Gabriel) 


### Testing as a first class citizen in the SDLC
Making systems testable is hard. Writing good tests is even harder. Introducing testing into legacy systems (which may not be particularly amenable to it) is even more difficult. Maintaining 'bad' or 'brittle' tests, especially in the face of technical refactors is a nightmare. Often, people will opt to either ditch the refactor or the suite of tests entirely: neither of these behaviors seem responsible from a group of people who hold the title 'engineer'. 

Why is this the case?

In my humble opinion, this happens not just because 'testing sucks'. It happens because we do _NOT_ treat testing as first class citizen. At best, we treat it as some abstract gate we need to pass through to get to production, and we approach it with a very mechanical and rote methodology. This approach is what I believe leads to so many tests that are perhaps good at documenting implementations but not good at documenting our domain. Although certainly better than nothing, this is not the kind of approach that makes anyone particularly excited about writing, reading or maintaining tests. Especially someone elses.

### Testing is 'a thing'. No really, it is...

Just like the motto 'Security by design', I believe we are overdue for a similar concept in testing. What happens in systems where developers consider security only at the end of the project? Very bad things. Much in the same way, I believe this is what happens when we consider testing only as a gate and with no love or creativity. Our dispassionate attitude is likely to lead to highly mediocre outcomes. 

Instead, what if testing was incorporated into _EVERY _ part of the SDLC, even in the *gasp* - design stage? What if we put the same amount of passion into the testing of the system as we did into the design of the system? Could we get as passionate about testing as we are about the new Hello-Kitten-Awesomo framework that we can't wait to use? Could this approach even lead us to reinforce, clarify and strengthen our requirements? I think the answer to all of these questions is a resounding 'Yes!'.

So how do we achieve this?

### Domains to the rescue

According to Eric Evans, domains are the main justification for your software. It should be the ONE thing your software does that no other software does or the one thing it does better than any other software. So a domain is to a piece of software what a core competency is to a business: it is the reason it exists at all. If this sounds like a pitch for domain driven development, you are right: it is. If you are wondering what this has to do with testing, the answer is simple: Absolutely everything. 

One of the loftiest ideals of testing is the ability for a test suite to represent a truly reliable living source of documentation for the system. In order to achieve this, we must try to align our thinking and testing strategies to the one part of your system that really matters. And that part is, yup you guessed it, the domain. The domain is one ring that binds them all, so to speak. We expect everyone to understand the domain: The developers, QA, Product, Executives, Marketing & sales and even the customers. If our tests are written and aligned to our domains, it also highly reduces the odds that the tests will be confused by competing domain definitions/concepts. Competing domain concepts are rare - maybe when transitioning from an old project to a completely new one. They are at least far more rare than competing implementations. Aligning to a domain makes our tests far more _resilient_ to change. 

If we talk about implementations this problem of competing approaches happens VERY frequently in real world projects. More so the older the project or code base is. Even more so as the number of contributors increases. We see code bases littered with the dead bodies of this or that library/pattern/framework that was going to save the world but ran out of time or money or knowledge or fame or people to advocate for it. And this process inevitably leads to what we so lovingly refer to as 'legacy' code. If we write tests that are more concerned with implementations than domains, then our tests simply become another 'part of the problem'. Another steaming pile we have to sort through when we need to make a change. However, if we can be really smart about our approach and write tests that are domain-centric, our test suite now becomes our strongest (if not BEST) ally in actually implementing changes in our system.

### Sounds easy

That is the problem. It is **NOT** easy. It is as easy as an elegant design or a beautifully crafted user interface. But if we invest in this and treat it as seriously as all our other first class citizens, I believe the payoff can be tremendous. 

Tests that are fast, not cryptic and that allow you refactor your code with ease. 

Imagine that...





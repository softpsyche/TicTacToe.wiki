### Testing as a first class citizen in the SDLC
Making systems testable is hard. Writing good tests is even harder. Introducing testing into legacy systems (which may not be particularly amenable to it) is even more difficult. Maintaining 'bad' or 'brittle' tests, especially in the face of technical refactors is a nightmare. Often, people will opt to either ditch the refactor or the suite of tests entirely: neither of these outcomes is desirable. 

Why is this the case?

In my humble opinion, this happens not just because 'testing sucks'. It happens because we do _NOT_ treat testing as first class citizen. At best, we treat it as some abstract gate we need to pass through to get to production, and we approach it with a very mechanical and rote methodology. This approach is what I believe leads to so many tests that are perhaps good at documenting implementations but not good at documenting our domain. Although certainly better than nothing, this is not the kind of approach that makes anyone particularly excited about writing, reading or changing tests. 

### Testing is 'a thing'. No really, it is...

Just like the motto 'Security by design', I believe we are overdue for a similar concept in testing. What happens in systems where developers consider security only at the end of the project? Very bad things. Much in the same way, I believe this is what happens when we consider testing only as a gate and with no love or creativity. Our dispassionate attitude is likely to lead to highly mediocre outcomes. 

Instead, what if testing was incorporated into _EVERY _ part of the SDLC, even in the *gasp* - design stage? What if we put the same amount of passion into the testing of the system as we did into the design of the system? Could we get as passionate about testing as we are about the new Hello-Kitten-Awesomo framework that we can't wait to use? Could this approach even lead us to reinforce, clarify and strengthen our requirements? I think the answer to all of these questions is: Yes. 

So how do we achieve this?

### Domains to the rescue

According to Eric Evans, domains are the reason your software exists at all. Your software should be _**REALLY**_ good at solving some specific problem, hopefully better than any other software out there. So a domain is to a software solution what a core competency is to a business. It should be the ONE thing your software does that no other software does or the one thing it does better than any other software. 





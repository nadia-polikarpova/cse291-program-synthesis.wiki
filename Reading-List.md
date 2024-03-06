*Note: the list of required papers beyond next week is subject to change!*

## Required Reading

### Week 2: EUSolver
Rajeev Alur, Arjun Radhakrishna, Abhishek Udupa: [Scaling Enumerative Program Synthesis via Divide and Conquer](https://arjunradhakrishna.github.io/publications/tacas2017.pdf). TACAS'17

**Questions:**
- What does EUSolver use as behavioral constraints? Structural constraint? Search strategy?
- What are the main two pruning/decomposition techniques EUSolver uses to speed up the search? What enables these techniques?
- What would a naive alternative to decision tree learning be for synthesizing branch conditions? What are the disadvantages of this alternative?

[Submit review here](https://docs.google.com/forms/d/e/1FAIpQLScXZP7oUo5mpbTpAc6vvvOFdL1-2lM3G3CJV8RrtMa13l2HFA/viewform?usp=sf_link)

### Week 3: Euphony

Woosuk Lee, Kihong Heo, Rajeev Alur, Mayur Naik: [Accelerating Search-Based Program Synthesis usingLearned Probabilistic Models](https://www.cis.upenn.edu/~alur/PLDI18.pdf). PLDI'18

**Questions:**
- What does Euphony use as behavioral constraints? Structural constraint? Search strategy? How are they different from EUSolver?

- Consider Fig 2b, where the synthesizer is unrolling the sentential form `Rep(x,"-",S)`. When the search is guided by a PHOG, it considers the weighted productions shown in Fig 2a (top). What would these productions look like if we replaced the PHOG with a PCFG? With 3-grams? Do you think these other probabilistic models would work as well as a PHOG?

- Consider Example 3.2. Explain in English the intuitive meaning of `h(S) = 0.1` and why it is the case.

- Consider Theorem 3.7. Give an example of sentential forms `n_i`, `n_j` and set of points `pts` such that `n_i` and `n_j` are equivalent on `pts` but not weakly equivalent.

[Submit review here](https://docs.google.com/forms/d/e/1FAIpQLSfCyb81Y7oJZLqaLmri8YKIhM8m79agsWYy1UJGZld5USZMiA/viewform?usp=sf_link)


### Week 4: BlinkFill

Rishabh Singh: [BlinkFill: Semisupervised Programming By Example for Syntactic String Transformations](http://www.vldb.org/pvldb/vol9/p816-singh.pdf). VLDB'16

**Questions:**
- What does BlinkFill use as behavioral constraints? Structural constraints? Search strategy?
- Write a program in the BlinkFill DSL (`L_s`) that extracts conference acronyms and years; the program should satisfy the following examples:
    - "Programming Language Design and Implementation (PLDI), 2019, Phoenix AZ" -> "PLDI 2019"
    - "Principles of Programming Languages (POPL), 2020, New Orleans LA" -> "POPL 2020",    
- How does BlinkFill use the IDG to help synthesis? (Is it used for pruning or prioritization? Does it make things faster or does it make the results better?)
- Why can BlinkFill "afford" to use constant tokens in its regexes and FlashFill cannot?

[Submit review here](https://docs.google.com/forms/d/e/1FAIpQLSeLK3NCLwSgLo5M5jujB_NcGCkB3W1bhcyqPqSOQpTEvL-xQA/viewform?usp=sf_link)

### Week 5: Brahma

Sumit  Gulwani, Susmit  Jha, Ashish  Tiwari, Ramarathnam  Venkatesan: [Synthesis of loop-free programs](http://www.csl.sri.com/users/tiwari/papers/pldi2011-bitvector.pdf). PLDI'11

**Questions:**
- What does Brahma use as behavioral constraints? Structural constraints? Search strategy?
- Brahma's SMT encoding has an integer variable *per component*, which denotes the line where the component is to be placed. An alternative encoding is to have an integer variable *per line*, which denotes which component is to be placed into that line. Compare these two alternatives in terms of the size of the search space and the amount of domain knowledge they require. When should I prefer one over the other?
- Consider the following modification of Brahma's synthesis problem: you are given `N` components, but your program is only allowed to use any `K` of them (for a fixed `K <= N`). How would you modify the SMT encoding in section 5 to enforce this restriction?
- Does the CEGIS loop in Fig 2 still work if the component specifications in $\phi_{lib}$ are imprecise? E.g. you can assume that one of the components has a trivial specification `true`.

[Submit review here](https://docs.google.com/forms/d/e/1FAIpQLSdXCBxKLPUFWFh6i7QqT1kOoEBlwRkWpbM6f8Ni-Rr4fCnI0A/viewform?usp=sf_link)

### Week 6: Sketch
Armando Solar-Lezama: [Program sketching](https://link.springer.com/content/pdf/10.1007%2Fs10009-012-0249-7.pdf). STTT’13

**Questions:**
- What does Sketch use as behavioral constraints? Structural constraints? Search strategy?
- Compare structural constraints of Sketch with those in SyGuS (i.e. RTGs) and in Brahma; which of those are more expressive?
- Consider extending the Sketch language with a new command, `abort`, that makes the program fail unconditionally. What should the denotational semantics of this command be, i.e. <a href="https://www.codecogs.com/eqnedit.php?latex=\mathcal{C}[[abort]]^{\tau}\langle&space;\sigma,&space;\Phi\rangle&space;=&space;?" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\mathcal{C}[[abort]]^{\tau}\langle&space;\sigma,&space;\Phi\rangle&space;=&space;?" title="\mathcal{C}[[abort]]^{\tau}\langle \sigma, \Phi\rangle = ?" /></a>
- Give an example of a *satisfiable* synthesis constraint that violates the Bounded Observation Hypothesis, and hence cannot be efficiently solved by CEGIS. More precisely, give an example of a formula *Q(c, x)*, where *c*, *x* are bit-vectors of size *n*, such that solving the constraint <a href="https://www.codecogs.com/eqnedit.php?latex=\exists&space;c.\forall&space;x.&space;Q(c,x)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\exists&space;c.\forall&space;x.&space;Q(c,x)" title="\exists c.\forall x. Q(c,x)" /></a> in the worst case would require <a href="https://www.codecogs.com/eqnedit.php?latex=2^n" target="_blank"><img src="https://latex.codecogs.com/gif.latex?2^n" title="2^n" /></a> CEGIS iterations.

[Submit review here](https://docs.google.com/forms/d/e/1FAIpQLSc7OE4GZdpEOeEGIrp1zB4KorRPc9gy_U5nEXDNE-Hz1dpWcw/viewform?usp=sf_link)

### Week 7: Synquid
Nadia Polikarpova, Ivan Kuraj, Armando Solar-Lezama: [Program synthesis from Polymorphic Refinement Types](https://cseweb.ucsd.edu/~npolikarpova/publications/pldi16.pdf). PLDI’16

**Questions:**
- What does Synquid use as behavioral constraints? Structural constraint? Search strategy?
- Find a typo in the Example is Section 3.2
- Can Synquid's Round-Trip Type Checking discard the following incomplete terms? Explain how or why not.  
  1. `inc ?? :: {Int | ν = 5}`, where `inc :: x:Int -> {Int | ν = x + 1}`
  1. `duplicate ?? :: {List Int | len ν = 5}`, where `duplicate :: xs:List a -> {List a | len ν = 2*(len xs)}`
  1. `nats ?? :: List Pos`, where `nats :: n:Nat -> {List Nat| len ν = n}`, `Nat = {Int | ν >= 0}`, `Pos = {Int | ν > 0}` 
- Compare Synquid's condition abduction mechanism to the one from EUSolver.

[Submit review here](https://docs.google.com/forms/d/e/1FAIpQLSdWNc2Z9zPw4CNYzus-s5ae8n63rfZlr2d2dSn0Ny0_4g5H9Q/viewform?usp=sf_link)


### Week 8: SuSLik
Nadia Polikarpova, Ilya Sergey: [Structuring the Synthesis of Heap-Manipulating Programs](https://cseweb.ucsd.edu/~npolikarpova/publications/suslik.pdf). POPL’19

**Questions:**
- What does SuSLik use as behavioral constraints? Structural constraint? Search strategy?
- Consider Frame rules in Fig. 1. This rule in general would not be sound if our programming language had mutable variables and assignment statements (such as `x := 1`). Why not? Give an example of a specification where it would be incorrect to apply the Frame rule in such an extended language.
- Sec 5.1 introduces the *invertible rule* optimization. Why is the Frame rule not invertible?

[Submit review here](https://docs.google.com/forms/d/e/1FAIpQLSestbJA2579fCl6B3LNsxchYUFIWhV2T0l0rLVo3HP639cnEQ/viewform?usp=sf_link)

### Week 9: Regae

Tianyi Zhang, London Lowmanstone, Xinyu Wang, Elena L. Glassman:
[Interactive Program Synthesis by Augmented Examples](https://glassmanlab.seas.harvard.edu/papers/ips_augex_uist20.pdf). UIST'20

**Questions:**
- What does Regae use as behavioral constraints? Structural constraint? Search strategy?
- Does the _semantic augmentation_ technique help enhance behavioral or structural constraints (or something else)? What about _data augmentation_?
- Line 10 in Algorithm 1 prunes a partial regex when it is infeasible, but the paper does not focus on how infeasibility is determined. Can you come up with a condition when a partial regex can be soundly rejected? Use the regex `concat(<num>,e2)` as an example.
- In the user study, they randomize the order in which the two tool variants are presented to a participant (i.e. control then treatment or treatment then control). Why is this important?

[Submit review here](https://docs.google.com/forms/d/e/1FAIpQLSdtH6IrtVNusVL7DxaQIJ_3X0zkZM4Lru-TQTKrgsj1LcazJw/viewform?usp=sf_link)

### Week 10: SatLM

Xi Ye, Qiaochu Chen, Isil Dillig, Greg Durrett:
[SatLM: Satisfiability-Aided Language Models Using Declarative Prompting](https://arxiv.org/abs/2305.09656). NeurIPS'23

**Questions**

- Consider the task in Fig 3. Write down the constraints in "SAT Solution" using the actual Z3Py interface and obtain the value of `joe_height` from Z3.
- Extend your code from the previous question to check for ambiguity. I.e. your code should be able to return the solution, UNSAT, or AMBIG.
- How could you improve the success rate of SATLM (e.g. by considering multiple LLM outputs or incorporating the feedback from the solver)?

[Submit review here](https://docs.google.com/forms/d/e/1FAIpQLSc1bjVWf-t_KARSOXaepRvHU1w1K9yGktKKPXM3mx3F9Q_q5Q/viewform?usp=sf_link)

<!--

### Week 10: Neural

Xinyun Chen, Chang Liu, Dawn Song:
[Execution-Guided Neural Program Synthesis](https://openreview.net/pdf?id=H1gfOiAqYm). ICLR'19

**Questions:**

- What does this paper use as behavioral constraints? Structural constraint? Search strategy?
- What is the key difference between their search/decoding technique and the "DP-Beam" constraints optimization in RobustFill?
- Can you think of optimizations that can be applied to the search decoding in this paper's setting?
- How would the execution-guidance work in case of a tree-based search decoding?
- The paper deals with loop generation by unrolling them and then applies the same reasoning as for conditionals. Does this guarantee that the technique can generate arbitrarily nested loops/if statements? Illustrate your reasoning on the following example:
```
while frontIsClear():
  move()
  if rightIsClear():
    turnRight()
    move()
    putMarker()
    turnLeft()
```

[Submit review here](https://docs.google.com/forms/d/e/1FAIpQLSdtZEq74LSfs0WbXmqns-vM4_UlzgECTUfxLJsu_ABELeZHfQ/viewform?usp=sf_link)

-->

## Recommended Reading

### Week 1

Gulwani: [Dimensions in Program Synthesis](https://dl.acm.org/citation.cfm?id=1836091). PPDP'10

Alur, Bodík, Juniwal, Martin, Raghothaman, Seshia, Singh, Solar-Lezama, Torlak, Udupa: [Syntax-guided synthesis](https://www.cis.upenn.edu/~alur/SyGuS13.pdf). FMCAD'13

### Week 2


Udupa, Raghavan, Deshmukh, Mador-Haim, Martin, Alur: [TRANSIT: specifying protocols with concolic snippets](http://acg.cis.upenn.edu/papers/pldi13_transit.pdf). PLDI'13

Albarghouthi, Gulwani, Kincaid: [Recursive Program Synthesis](http://pages.cs.wisc.edu/~aws/papers/cav13a.pdf). CAV'13

Barke, Peleg, Polikarpova. [Just-in-Time Learning for Bottom-Up Enumerative Synthesis](https://cseweb.ucsd.edu/~npolikarpova/publications/oopsla20-probe.pdf). OOPSLA'20.

Phothilimthana, Thakur, Bodik, Dhurjati: [Scaling Up Superoptimization](https://people.eecs.berkeley.edu/~mangpo/www/papers/lens-asplos16.pdf). ASPLOS’16

Lee: [Combining the top-down propagation and bottom-up enumeration for inductive program synthesis](https://dl.acm.org/doi/10.1145/3434335) POPL'21

Smith, Albarghouthi [Program Synthesis with Equivalence Reduction](http://pages.cs.wisc.edu/~aws/papers/vmcai19.pdf). VMCAI'19

Feser, Chaudhuri, Dillig: [Synthesizing Data Structure Transformations from Input-Output Examples](http://www.cs.utexas.edu/~isil/pldi15b.pdf). PLDI 2015

### Week 3

Balog, Gaunt, Brockschmidt, Nowozin, Tarlow: [DeepCoder: Learning to Write Programs](https://arxiv.org/pdf/1611.01989). ICLR'17

Bielik, Raychev, Vechev. [PHOG: Probabilistic Model for Code](http://www.srl.inf.ethz.ch/slides/ICML16_PHOG.pdf). ICML’16

Barke, Peleg, Polikarpova. [Just-in-Time Learning for Bottom-Up Enumerative Synthesis](https://cseweb.ucsd.edu/~npolikarpova/publications/oopsla20-probe.pdf) . OOPSLA'20.

Shi, Bieber, Singh [TF-Coder: Program Synthesis for Tensor Manipulations](https://arxiv.org/abs/2003.09040) . TOPLAS'22

<!--
Raychev, Vechev, Yahav. [Code Completion with Statistical Language Models](http://www.cs.technion.ac.il/~yahave/papers/pldi14-statistical.pdf). PLDI'14

Pu, Narasimhan, Solar-Lezama, Barzilay: [sk_p: a neural program corrector for MOOCs](https://dl.acm.org/citation.cfm?id=2989222). SPLASH'16

Menon, Tamuz, Gulwani, Lampson, Kalai: [A Machine Learning Framework for Programming by Example](https://www.cse.iitk.ac.in/users/cs365/2014/_papers/menon-tamuz-13-icml_learning-to-program-by-example.pdf). ICML'13
-->

### Week 4

Gulwani: [Automating string processing in spreadsheets using input-output examples](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/popl11-synthesis.pdf). POPL'11

Le, Gulwani: [FlashExtract: a framework for data extraction by examples](https://dl.acm.org/citation.cfm?doid=2594291.2594333). PLDI'14

Polozov, Gulwani: [FlashMeta: a framework for inductive program synthesis](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/oopsla15-pbe.pdf). OOPSLA’15

Wang, Dillig, Singh: [Program synthesis using abstraction refinement](https://dl.acm.org/citation.cfm?doid=3158151). POPL'18

Koppel, Guo, de Vries, Solar-Lezama, Polikarpova: [Searching Entangled Program Spaces](https://dl.acm.org/doi/abs/10.1145/3547622). ICFP'22

Willsey, Nandi, Wang, Flatt, Tatlock, Panchekha: [egg: Fast and Extensible Equality Saturation](https://dl.acm.org/doi/10.1145/3434304). POPL’21

<!--
Vijayakumar, Mohta, Polozov, Batra, Jain, Gulwani [Neural-Guided Deductive Search for Real-Time Program Synthesis from Examples](https://www.microsoft.com/en-us/research/uploads/prod/2018/01/main-ml2search.pdf). ICLR'18

Gvero, Kuncak, Kuraj, Piskac: [Complete completion using types and weights](http://www.cs.yale.edu/homes/piskac/papers/2013GveroETALCompletion.pdf) PLDI'13

Feng, Martins, Wang, Dillig, Reps: [Component-based synthesis for complex APIs](https://www.cs.utexas.edu/~isil/sypet-popl17.pdf). POPL'17
-->

### Week 5

Schkufza, Sharma, Aiken: [Stochastic program optimization](https://cacm.acm.org/magazines/2016/2/197428-stochastic-program-optimization/fulltext). CACM’16

Shi, Steinhardt, Liang: [FrAngel: Component-Based Synthesis with Control Structures](https://arxiv.org/abs/1811.05175). POPL'19


Nieuwenhuis, Oliveras, Tinelli: [Solving SAT and SAT Modulo Theories: From an abstract Davis--Putnam--Logemann--Loveland procedure to DPLL(T)](https://dl.acm.org/citation.cfm?id=1217859). JACM'06

Jha, Gulwani, Seshia, Tiwari: [Oracle-guided component-based program synthesis](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/icse10_synthesis.pdf). ICSE’10

Feng, Martins, Bastani, Dillig: [Program synthesis using conflict-driven learning](https://www.cs.utexas.edu/~isil/pldi18-neo.pdf). PLDI'18

### Week 6

Torlak, Bodik: [A Lightweight Symbolic Virtual Machinefor Solver-Aided Host Languages](https://homes.cs.washington.edu/~emina/doc/rosette.pldi14.pdf). PLDI'14

### Week 7

Osera, Zdancewic: [Type-and-example-directed program synthesis](http://www.cis.upenn.edu/~stevez/papers/OZ15.pdf). PLDI'15

Frankle, Osera, Walker, Zdancewic: [Example-directed synthesis: a type-theoretic interpretation](https://www.cs.princeton.edu/~dpw/papers/type-synthesis-popl-2016.pdf). POPL'16

Düdder, Martens, Rehof: [Staged Composition Synthesis](https://link.springer.com/chapter/10.1007%2F978-3-642-54833-8_5). ESOP'14

Scherer, Rémy: [Which simple types have a unique inhabitant?](http://gallium.inria.fr/~scherer/drafts/unique_stlc_sums.pdf). ICFP'15

Knoth, Wang, Polikarpova, Hoffman: [Resource-Guided Program Synthesis](https://cseweb.ucsd.edu/~npolikarpova/publications/pldi19.pdf). PLDI'19

### Week 8

Srivastava, Gulwani, Foster: [From program verification to program synthesis](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/popl10_synthesis.pdf). POPL'10

Qiu, Solar-Lezama: [Natural Synthesis of Provably-Correct Data-Structure Manipulations](https://engineering.purdue.edu/~xqiu/natural-synthesis.pdf). OOPSLA'17

Kneuss, Kuraj, Kuncak, Suter: [Synthesis modulo recursive functions](http://lara.epfl.ch/~kuncak/papers/KneussETAL13SynthesisModuloRecursiveFunctions.pdf). OOPSLA’13

Manna, Waldinger: [Synthesis: Dreams → Programs](https://ieeexplore.ieee.org/document/1702636). TSE'79

Manna, Waldinger: [A Deductive Approach to Program Synthesis](https://pdfs.semanticscholar.org/ceb3/163c56465fda5fef591d0ff0a6c7f434a04d.pdf). TOPLAS'80

Reynolds, Deters, Kuncak, Tinelli, Barrett: [Counterexample-Guided Quantifier Instantiation for Synthesis in SMT](lara.epfl.ch/~reynolds/cav15a.pdf). CAV'15

### Week 9

Sarah E. Chasins, Maria Mueller, Rastislav Bodík: [Rousillon: Scraping Distributed Hierarchical Web Data](https://schasins.com/assets/papers/rousillon.pdf) UIST'18

Ian Drosos, Titus Barik, Philip J. Guo, Robert DeLine, Sumit Gulwani: [Wrex: A Unified Programming-by-Example Interaction for Synthesizing Readable  Code for Data Scientists](https://www.microsoft.com/en-us/research/uploads/prod/2020/03/chi20c-sub4932-cam-i16.pdf). CHI'20

Kasra Ferdowsifard, Allen Ordookhanians, Hila Peleg, Sorin Lerner, Nadia Polikarpova: [Small-Step Live Programming by Example](https://cseweb.ucsd.edu/~npolikarpova/publications/uist20.pdf). UIST'20

Michael B. James, Zheng Guo, Ziteng Wang, Shivani Doshi, Hila Peleg, Ranjit Jhala, Nadia Polikarpova: [Digging for Fold: Synthesis-Aided API Discovery for Haskell](https://cseweb.ucsd.edu/~npolikarpova/publications/oopsla20-hplus.pdf). OOPSLA'20.

Hila Peleg, Roi Gabay, Shachar Itzhaky, Eran Yahav: [Programming with a Read-Eval-Synth Loop](https://cseweb.ucsd.edu/~hpeleg/resl-oopsla20.pdf).
OOPSLA 2020

<!--

Aws Albarghouthi, Loris D’Antoni, Samuel Drews: [Repairing Decision-Making Programs UnderUncertainty](http://pages.cs.wisc.edu/~aws/papers/cav17)

Loncaric, Torlak, Ernst: [Fast synthesis of fast collections](https://homes.cs.washington.edu/~mernst/pubs/collection-synthesis-pldi2016.pdf). PLDI'16

Loncaric, Ernst, Torlak: [Generalized data structure synthesis](https://homes.cs.washington.edu/~mernst/pubs/generalized-synthesis-icse2018.pdf). ICSE'18

Vu Le, Sumit Gulwani: [FlashExtract: a framework for data extraction by examples](https://www.microsoft.com/en-us/research/publication/flashextract-framework-data-extraction-examples/). PLDI'14

Inala, Singh: [WebRelate: integrating web data with spreadsheets using examples](https://dl.acm.org/citation.cfm?doid=3177123.3158090). POPL'17

Gascón, Tiwari, Carmer, Mathur: [Look for the Proof to Find the Program: Decorated-Component-Based Program Synthesis](http://umathur3.web.engr.illinois.edu/papers/synudic-cav2017.pdf), CAV'17

Chenglong Wang, Alvin Cheung, Rastislav Bodík:
[Synthesizing highly expressive SQL queries from input-output examples](https://scythe.cs.washington.edu/media/scythe-pldi.pdf), PLDI'17

Yaghmazadeh, Wang, Dillig, Dillig: [SQLizer: Query Synthesis from Natural Language](https://www.cs.utexas.edu/~isil/sqlizer.pdf). OOPSLA'17

Feng, Martins, Van Geffen, Dillig, Chaudhuri: [Component-based synthesis of table consolidation and transformation tasks from examples](https://www.cs.rice.edu/~sc40/pubs/pldi17-morpheus.pdf). PLDI'17

Singh, Meduri, Elmagarmid, Madden, Papotti, Quiané-Ruiz, Solar-Lezama, Tang:
[Synthesizing Entity Matching Rules by Examples](http://www.vldb.org/pvldb/vol11/p189-singh.pdf) VLDB'17

Tian, Luo, Sun, Ellis, Freeman, Tenenbaum, Wu: [Learning to Infer and Execute 3D Shape Programs](https://openreview.net/forum?id=rylNH20qFQ) ICLR'19

Ellis, Solar-Lezama, Tenenbaum: [Unsupervised Learning by Program Synthesis](https://papers.nips.cc/paper/5785-unsupervised-learning-by-program-synthesis.pdf) NeurIPS'15

Barke, Kunkel, Polikarpova, Meinhardt, Bakovic, Bergen: [Constraint-based Learning of Phonological Processes](https://cseweb.ucsd.edu/~npolikarpova/publications/emnlp19.pdf) EMNLP'19

Verma, Murali, Singh, Kohli, Chaudhuri. [Programmatically Interpretable Reinforcement Learning](https://arxiv.org/pdf/1804.02477.pdf) ICML'18
-->

### Week 10

Jacob Devlin, Jonathan Uesato, Surya Bhupatiraju, Rishabh Singh, Abdel-rahman Mohamed, Pushmeet Kohli.
[RobustFill: Neural Program Learning under Noisy I/O](https://arxiv.org/pdf/1703.07469.pdf)

Ashwin K. Vijayakumar, Dhruv Batra, Abhishek Mohta, Prateek Jain, Oleksandr Polozov, Sumit Gulwani.
[Neural-Guided Deductive Search for Real-Time Program Synthesis from Examples](https://www.microsoft.com/en-us/research/uploads/prod/2018/01/main-ml2search.pdf)

Mark Chen et al. [Evaluating Large Language Models Trained on Code](https://arxiv.org/abs/2107.03374)

Jacob Austin, Augustus Odena, Maxwell Nye, Maarten Bosma, Henryk Michalewski, David Dohan, Ellen Jiang, Carrie Cai, Michael Terry, Quoc Le, Charles Sutton. [Program Synthesis with Large Language Models](https://arxiv.org/abs/2108.07732)

<!--

Torlak, Bodik: [Growing Solver-Aided Languages with ROSETTE](https://homes.cs.washington.edu/~emina/pubs/rosette.onward13.pdf). Onward!’13

Pu, Narasimhan, Solar-Lezama, Barzilay: [sk_p: a neural program corrector for MOOCs](https://dl.acm.org/citation.cfm?id=2989222). SPLASH'16

Itzhaky, Singh, Solar-Lezama, Yessenov, Lu, Leiserson, Chowdhury: [Deriving Divide-and-Conquer Dynamic Programming Algorithms Using Solver-Aided Transformations](http://people.csail.mit.edu/shachari/dl/oopsla2016.pdf). OOPSLA'16

Kamil, Cheung, Itzhaky, Solar-Lezama [Verified Lifting of Stencil Computations](https://people.csail.mit.edu/asolar/papers/KamilCIS16.pdf). PLDI'16

-->

## Related courses

- Roopsha Samanta's [course](https://www.cs.purdue.edu/homes/roopsha/cs560rap/s21/index.html) at Purdue on program verification and synthesis
- Isil Dillig's [course](https://www.cs.utexas.edu/~isil/cs389L/) at the University of Texas at Austin on decision procedures and program verification
- Armando Solar-Lezamma's [course](https://stellar.mit.edu/S/course/6/sp15/6.885/materials.html) at MIT on program synthesis
- Emina Torlak's [course](https://courses.cs.washington.edu/courses/cse507/17wi/index.html) at University of Washington on program verification and synthesis
- Rajeev Alur's [course](https://www.cis.upenn.edu/~alur/cis673.html) at University of Pennsylvania on program verification, analysis and synthesis
- Aarti Gupta's [course](https://www.cs.princeton.edu/courses/archive/fall16/cos516/index.html) at Princeton University on program verification and synthesis





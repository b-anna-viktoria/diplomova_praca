# Implementation of an abduction algorithm based on MARCO in the CATS solver
+ Author: Bc. Anna Viktória Bothová
+ Supervisor: Mgr. Janka Boborová
+ Consultant: Mgr. Júlia Pukancová, PhD.

### Annotation

Abduction is a type of reasoning that explains observed phenomena by identifying their possible causes (explanations) based on available background knowledge. Methods based on HS-trees belong to the most general approaches, enabling a systematic exploration of the explanation space and the step-by-step computation of all possible explanations. These methods require model computation, which is not a service commonly provided by reasoners. Therefore, we aim to explore an alternative approach inspired by the MARCO algorithm, which does not rely on models.

### Main goals of this thesis:

1. Analysis of the state of the art, including the existing abduction tool CATS, the principles of HS-tree-based methods, and the incomplete MergeXplain method.
2. Design and modular implementation of an abduction algorithm inspired by the MARCO algorithm and incorporating the MergeXplain method.
3. Optimisation of the implemented abduction algorithm.
4. Empirical evaluation of the implemented algorithm and its comparison with HS-tree-based methods.

### Summary of completed tasks:
+ studying literature about description logics and ontologies - November 2025
+ studying literature about abduction and tree-based abduction algorithms - December 2025 and January 2026
+ getting to know the CATS solver (structure, classes, workflow) - February 2026
+ implementing/debugging the first version of the new algorithm - March 2026
+ implementing optimisations (blocking) of the algorithm and experimenting with alternative versions + creating unit tests + testing - April and May 2026
+ writing the State of the art (theoretical background) part of the thesis - Summer 2026
+ implementing 3 versions of the MARCO algorithm - original/ reverse approach with modular Grow and Shrink + testing - September and October 2026
+ adding MARCO specific parameters to the level logs, writing the text about the implementation of the algorithm - November 2026
+ testing the 3 versions of the MARCO algorithm on the LUBM dataset - December 2026

### Detailed calendar of completed tasks:
+ **November 13-20 2025**
  - Studying literature - description logics (syntax, semantics, reasoning)
+ **November 20-27 2025**
  - Studying ontologies
  - Getting familiar with Protege tool
+ **November 27 - December 4 2025**
  - Studying literature - abduction
+ **December 4-11 2025**
  - Studying MHS algorithm (for abduction)
+ **December 11-18 2025**
  - Studying variants of MHS algorithm (HST, RCT)
+ **December 18 2025- February 18 2026**
  - Studying MARCO algorithm
  - Getting familiar with CATS solver - running code on different inputs
+ **February 18-25 2026**
  - Writing pseudocode - MARCO for abduction
  - Starting implementing MARCO algorithm in CATS solver
+ **February 25 - March 11 2026**
  - Implementing the first version of MARCO
  - Incorporating the implementation into the CATS solver
+ **March 11-18 2026**
  - Debugging and testing the first version of MARCO
  - Proposing and researching possible data structures for MARCO - e.g. bitmap
+ **March 18-25 2026**
   - Implementing filtering of non-minimal explanations to MARCO
   - Testing on multiple smaller inputs
+ **March 25 - April 1 2026**
   - Improving MARCO - removing the generation of permutations of the same subclass
   - Implementing subset/superset checks
 + **April 1-8 2026**
     - Debugging subset checks
     - Adding MARCO switch to the solver
+ **April 8-22 2026**
  - Creating unit tests
  - Studying classes BitSet and BitInteger
  - Creating the template of the thesis in latex
+ **April 22-29 2026**
   - Creating a webpage for the Project seminar
   - Updating the algorithm, so it uses type BitSet
+ **April 29 - May 6 2026**
    - Creating a presentation for the Project seminar
    - Finalizing the thesis template
    - Implementing blocking and pruning in the algorithm
+  **May 6-13 2026**
   - Finalizing the presentation
   - Starting implementing the reverse order (biggest to smallest) of the subset enumeration
+  **Summer 2026**
   - Writing the State of the art (DLs, abduction, existing algorithms etc.) part of the thesis
   - Working on the reverse order implementation
+  **September 23-30 2026**
   - Merging the updated main branch into the MARCO branch
   - Fixing conflicts and bugs (e.g. not including required depth parameter for MARCO)
   - Running unit tests
+  **September 30 - October 7 2026**
   - Merging the updated main branch into the MARCO branch
   - Fixing conflicts and bugs (e.g. not including required depth parameter for MARCO)
   - Running LUBM unit tests
+  **October 7-14 2026**
   - Implementing basic Shrink and Grow functions for the MARCO algorithm
+  **October 14-21 2026**
   - Implementing linear Shrink and Shrink using QXP for MARCO algorithm
   - Separating Shrink and Grow to individual classes, so the code is more modular
+  **October 21-28 2026**
   - Creating 3 versions of MARCO: orginal MARCO with linear Grow, reverse MARCO with linear Grow and linear Shrink, reverse MARCO with linear Grow and QXP Shrink
   - Adding switches for the different algorithms
+  **October 28 - November 4 2026**
   - Adding alternative names for MARCO algorithms for the switches
   - Examining how level logs work for the MARCO algorithm in the CATS solver
+  **November 4-11 2026**
   - Adding new parameters (specific for MARCO) to the level logs
+  **November 11-18 2026**
   - Writing text about the implementation of the algorithm
   - Planning how random MARCO could be implemented
+  **November 18-23 2026**
   - Setting optimalization parameters for the MARCO algorithm
   - Merging the MARCO code with logs for memory measurements
+  **November 23 - December 2 2026**
   - Fixing conflicts and bugs in the merged codebase
   - Updating this webpage
   - Creating the presentation
+  **December 2-9 2026**
   - Finishing the presentation
   - Adding pseudocode and tables into the text of the thesis
   - Generating inputs for evaluation


### Calendar of planned tasks:
+ testing the versions of the algorithm on multiple inputs
+ possibly implementing 2 more versions of MARCO
+ evaluating the performance of the different versions of MARCO
+ comparing the performance to other methods

The implementation is available as part of the [CATS solver](https://github.com/Comenius-Abduction-Team/CATS-Abduction-Solver/tree/marco).

PDF version of the thesis: [master thesis](master_thesis.pdf) - change PDF

PDF version of the presentation: [presentation](prezentacia.pdf) - change PDF

Literature:
1. Elsenbroich, C., et al., 2006. A case for abductive reasoning over ontologies. In OWLED. Vol. 216 of CEUR-WS
2. Homola, M., et al., 2023. Merge, explain, iterate: A combination of MHS and MXP in an ABox abduction solver. In JELIA. Vol. 14281 of LNCS, Springer Nature
3. Liffiton, M. H., et al., 2016. Fast, flexible MUS enumeration. In Constraints An Int. J., 21(2), pp. 223–250.
4. Shchekotykhin, K. M., et al., 2015. MergeXplain: Fast computation of multiple conflicts for diagnosis. In IJCAI 2015, AAAI Press, pp. 3221–3228.


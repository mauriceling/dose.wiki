1. Organization of biological entities from chromosome, genome (consisting of one or more chromosomes), organism (consisting of one genome), population (consisting of one or more organisms). **Reference: Foundational paper; Lim et al., 2010.**
2. Random mutation operators - point, insertion, deletion, inversion, duplication, and translocation. **Reference: Foundational paper; Lim et al., 2010.**
3. Regional (known mutation) mutation operators - point, insertion, deletion, inversion, duplication, and translocation. **Reference: Foundational paper; Lim et al., 2010.**
4. Separation of background mutation rate and additional (on top of background mutation rate) mutation rate. **Reference: Foundational paper; Lim et al., 2010.**
5. 32-character random name generated for each organism. **Reference: version 1.0.0.**
6. Organism status - alive, vitality, parents, age, gender, lifespan, fitness, blood, identity, deme, location, and death reasons. **Reference: Foundational paper; Lim et al., 2010; and version 1.0.0.**
7. Population freeze and revival. **Reference: Foundational paper; Lim et al., 2010.**
8. Crossover operator between 2 chromosomes. **Reference: Foundational paper; Lim et al., 2010.**
9. 3-dimensional cubic/rectangular world of one or more ecological cells. **Reference: Foundational paper; Ling, 2012.**
10. Rajaraga interpreter to decode/express genome. **Reference: Foundational paper; Ling, 2012.**
11. Bury and excavate the 3-dimensional world. **Reference: Foundational paper; Ling, 2012.**
12. Organism status - new identity generated for each organism and descendants. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
13. Organism status - location of descendant recorded. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
14. Organism status - deme of descendant recorded. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
15. List of 29 parameters for a simulation - simulation_name, population_names, population_locations, deployment_code, chromosome_bases, background_mutation, additional_mutation, mutation_type, chromosome_size, genome_size, max_tape_length, clean_cell, interpret_chromosome, max_codon, population_size, eco_cell_capacity, world_x, world_y, world_z, goal, maximum_generations, fossilized_ratio, fossilized_frequency, print_frequency, ragaraja_version, ragaraja_instructions, eco_buried_frequency, database_file, and database_logging_frequency. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
16. List of 15 functions for a simulation - organism_movement, organism_location, ecoregulate, update_ecology, update_local, report, fitness, mutation_scheme, prepopulation_control, mating, postpopulation_control, generation_events, population_report, database_report, and deployment_scheme. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
17. Simulation parameters - simulation_name to store name of simulation. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
18. Simulation parameters - population_names to store one or more population names. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
19. Simulation parameters - population_locations to define the centroid location of population(s). **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
20. Simulation parameters - deployment_code to define how population(s) are deployed into the world. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
21. Simulation parameters - chromosome_bases to define allowable characters for use as chromosomal bases. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
22. Simulation parameters - background_mutation to define background mutation rate. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
23. Simulation parameters - mutation_type to define default type of mutation. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
24. Simulation parameters - chromosome_size to define initial size of a chromosome. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
25. Simulation parameters - genome_size to define the initial number of chromosome(s) for each organism. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
26. Simulation parameters - max_tape_length to define the number of cells to act as cytoplasm. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
27. Simulation parameters - clean_cell to define whether a new cytoplasm is needed for each expression. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
28. Simulation parameters - interpret_chromosome to define whether the genome is expressed (interpreted by Rajaraga). **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
29. Simulation parameters - max_codon to define the maximum number of codons to express. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
30. Simulation parameters - population_size
31. Simulation parameters - eco_cell_capacity
32. Simulation parameters - world_x, world_y, world_z to define the size of world in x, y, and z coordinates. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
33. Simulation parameters - maximum_generations
34. Simulation parameters - fossilized_ratio
35. Simulation parameters - fossilized_frequency
36. Simulation parameters - print_frequency
37. Simulation parameters - ragaraja_version
38. Simulation parameters - ragaraja_instructions
39. Simulation parameters - eco_buried_frequency
40. Simulation parameters - database_file to define the file name of logging database. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
41. Simulation parameters - database_logging_frequency to define the interval of database logging. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**

xx. Sequential simulation - organism by organism mutation and mating within a cell, cell by cell processing until all ecological cells are processed. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
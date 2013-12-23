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
17. Simulation revival - Continuation of simulation from an \*.eco file and \*.gap file for a number of generations. **Reference: [Example 06](https://github.com/mauriceling/dose/blob/master/examples/06_revive_simulation_01.py).**
18. Simulation revival - Continuation of simulation from a database file for a number of generations. **Reference: [Example 08](https://github.com/mauriceling/dose/blob/master/examples/08_revive_simulation_03.py).**


xx. Sequential simulation - organism by organism mutation and mating within a cell, cell by cell processing until all ecological cells are processed. **Reference: [Example 01](https://github.com/mauriceling/dose/blob/master/examples/01_basic_functions_one_cell_deployment.py).**
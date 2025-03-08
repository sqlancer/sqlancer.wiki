# Contributor Guidance

When reaching out to us, please understand that we might not respond to overly generic messages that could be sent to any of the GSoC organizations. We appreciate specific and informed requests, thoughts, or ideas.

To maximize your chance of submitting a successful proposal, we recommend the following:
* Read the [GSoC student guide](https://google.github.io/gsocguides/student/).
* Go through the SQLancer resources, in particular, the [CONTRIBUTING.md](https://github.com/sqlancer/sqlancer/blob/master/CONTRIBUTING.md) document as well as the [SQLancer YouTube tutorial](https://www.youtube.com/playlist?list=PLm7ofmclym1E2LwBeSer_AAhzBSxBYDci).
* Join the [SQLancer Slack](https://join.slack.com/t/sqlancer/shared_invite/zt-eozrcao4-ieG29w1LNaBDMF7OB_~ACg), which is the main means of communication used by the SQLancer developers, and introduce yourself. We also encourage you to share your ideas with us using this platform, so we can support you with your proposal.
* It would significantly strengthen your case if you could show your aptitude by finding an opportunity to create one or multiple PRs. Refactorings would be a low-hanging fruit. For example, you could factor out common functionality in statement generators [like in a previous PR for `UPDATE` SQL statements](https://github.com/sqlancer/sqlancer/pull/662). As another example, you could [update an outdated database system version](https://github.com/sqlancer/sqlancer/blob/main/README.md#faq).

# Projects Ideas

## Adding Grammars to Test New Database Systems

SQLancer supports close to 20 database systems (see the subdirectories with the relevant database names at [src/sqlancer](https://github.com/sqlancer/sqlancer/tree/master/src/sqlancer)). Adding support for a new database system involves developing generators that generate SQL statements specific to the database system under test. The process of adding a new database system is described in the [CONTRIBUTING.md](https://github.com/sqlancer/sqlancer/blob/master/CONTRIBUTING.md#implementing-support-for-a-new-dbms) guide.

Recently, we have developed a new domain-specific language called [SQL Generation Language (SGL)](https://github.com/albertZhangTJ/sqlancer-lancerfuzz/tree/grammar_optimization/src/lancerfuzz) which should be used to aid you with this process. SGL takes in a grammar file that describes syntaxes of the target SQL dialect. The language is designed based on [ANTLR](antlr.org) which describes context-free grammars (to be exact, parser expression grammars) for parsing, on top of which language constructs for maintaining fuzzing contexts and enforcing semantic constraints are added. 

* **Required skills**: Experience with using Git as well as basic SQL knowledge is expected
* **Expected size**: Either 175 or 350 hour
* **Difficulty**: Medium
* **Expected outcomes**: Support for one (or multiple) new database systems as well as reporting of bugs found in that system
* **Potential mentors**: [@albertZhangTJ](https://github.com/albertZhangTJ)

Various additional hints:

* Most implementations use JDBC, which is well-supported by SQLancer.
* To get an idea of what database systems you could consider supporting, the [DB-Engines ranking](https://db-engines.com/en/ranking/relational+dbms) or the [Database of Databases](https://dbdb.io/) might be useful.
* It would be useful to first contact the developers of the database system to check whether they would welcome a testing effort of their system.

## Adding a Feedback-guided Fuzzing Approach

Currently, the main approach used by SQLancer to generate test cases is generation-based and black-box. The goal of this project is to add mutation-based fuzzing support to SQLancer. To this end, random decisions in the generators (mostly implemented in the [Randomly class](https://github.com/sqlancer/sqlancer/blob/8f4966a1b67dff22951f2bf3e0a02ad301fb86f1/src/sqlancer/Randomly.java)) should be recorded as seed inputs (so-called [decision seeds](https://arxiv.org/pdf/2109.11277)), and further mutated. Different ways of measuring whether a test input triggers an interesting behavior should be tried and experimented with; for example, [query plans are one potential feedback signal](https://arxiv.org/pdf/2312.17510).

* **Required skills**: Strong Java skills are essential and experience with using Git as well as basic SQL knowledge is expected
* **Expected size**: Either 175 or 350 hour
* **Difficulty**: Medium
* **Expected outcomes**: Initial prototype that can be merged into the main SQLancer repository
* **Potential mentors**: [@albertZhangTJ](https://github.com/albertZhangTJ)

## Adding support for latest Postgres version

Today, SQLancer only supports Postgres version 12, which became [End-of-Life](https://www.postgresql.org/support/versioning/) in Nov 2024. The goal of this project is to advance SQLancer to support the latest version of Postgres, which would involve not just modifying generators to address deprecations and new features launched.

Changes in a Postgres version can be reviewed in the release notes (for e.g. in order to make SQLancer support version 17 of Postgres, the [v17 release notes](https://www.postgresql.org/docs/release/17.0/) would highlight the key changes). A stretch goal would be to add support for features, such as additional data-types (JSON), procedural extensions, etc. Additionally, for databases that are already supported by SQLancer, it would be beneficial to extend support to their latest versions.

- **Required skills**: Strong Java skills are essential and experience with using Git as well as basic SQL knowledge is expected
- **Expected size**: Either 175 or 350 hour
- **Difficulty**: Medium
- **Expected outcomes**: Support the latest version of Postgres (HEAD branch)
- **Potential mentors**: [@robins](https://github.com/robins)

## Architecture redesign for SQLancer

SQLancer has undergone efforts to redesign its architecture to improve reusability of test oracles across different database management systems (DBMSes). However, this effort faced challenges due to incorrect assumptions regarding the DBProvider and DBConnection components. For example, the majority of DBMSes have a JDBC implementation, but [CnosDB](https://github.com/sqlancer/sqlancer/tree/main/src/sqlancer/cnosdb/client) does not, requiring the development of a custom client. This means that  common test oracle will not work in such cases.

The goal of this project is to design and implement a common connection mechanism that will standardize how oracles send and receive data from DBMSes. By doing so, we aim to reduce code duplication, simplify the integration of new DBMSes, and facilitate further development in SQLancer. Additionally, we aim to continue the creation of common test oracles, particularly by expanding on the subtypes of Ternary Logic Partitioning ([see implementation for Postgres](https://github.com/sqlancer/sqlancer/tree/main/src/sqlancer/postgres/oracle/tlp)).


- **Required skills**: Moderate Java programming skills and Unix/Linux familiarity. SQL knowledge is not necessary
- **Expected size**: 175 hours
- **Difficulty**: Medium
- **Expected outcomes**: A unified connection component and more implementations of common test oracles 
- **Potential mentors**: [@malwaregarry](https://github.com/malwaregarry)

## Supporting Automated Scripts for DBMS Deployment
SQLancer is a tool to automatically test Database Management Systems, but setting up the corresponding DBMS instances for testing demands significant manual effort. Beginners often find it challenging to navigate the process, which involves carefully reading documentation to build and start the server, followed by configuring SQLancer to initiate fuzzing.

The goal of this project is to develop a suite of automation scripts that streamline the entire process: automatically building DBMSs, starting them, configuring SQLancer, and launching tests. Docker is a potential solution. Additionally, providing these unified deployment scripts can make the bug reproduction both simpler and more reliable.

- **Required skills**: Moderate Docker and Unix/Linux familiarity. SQL or Java knowledge is not necessary
- **Expected size**: Either 90 or 175 hours
- **Difficulty**: Easy
- **Expected outcomes**: Scripts to deploy the DBMS and start SQLancer testing
- **Potential mentors**: [@suyZhong](https://github.com/suyZhong)

## Automating Testing Workflow of SQLancer

SQLancer supports close to 20 database systems (see the subdirectories with the relevant database names at [src/sqlancer](https://github.com/sqlancer/sqlancer/tree/master/src/sqlancer)); however, testing a new DBMS demands manual tasks such as building the system, starting the DBMS server, running SQLancer to execute tests, and subsequently reporting any discovered bugs.

To address these challenges, the project will design and implement an intelligent automation tool--potentially leveraging a large language model (LLM) agent--that delivers a push-button testing procedure. This tool will automatically build and initiate the DBMS server according to its documentation, run SQLancer tests, and generate bug reports automatically.

- **Required skills**: Moderate Python programming skills, Docker and Unix/Linux familiarity. SQL or Java knowledge is not necessary
- **Expected size**: 350 hours
- **Difficulty**: Hard
- **Expected outcomes**: An LLM agent that can automatically deploy the DBMS and start SQLancer testing
- **Potential mentors**: [@suyZhong](https://github.com/suyZhong)

## Integrating Published Testing Approaches into SQLancer

Various effective automated testing approaches for database systems [such as Differential Query Execution (DQE)](https://ieeexplore.ieee.org/document/10172736) have been published, but not integrated into SQLancer. The goal of this project is to integrate DQE and potentially also other testing approaches into SQLancer.

The integration should happen while minimizing invasive changes to the existing architecture and aiming to make it easier to integrate future approaches. Thus, this project will require understanding SQLancer's architecture and how existing approaches could be elegantly integrated.

- **Required skills**: Java programming skills. SQL knowledge is not necessary
- **Expected size**: 175 hours
- **Difficulty**: Medium
- **Expected outcomes**: Integration of DQE and potentially other automated testing approaches 
- **Potential mentors**: [@JensonSung](https://github.com/JensonSung)

## Enhancing SQLancer with External Reducer Support

This project aims to improve SQLancer’s test reduction framework by enabling seamless integration of external reducers. Currently, SQLancer includes an experimental delta-debugging approach using `StatementReducer` and `ASTBasedReducer`, but these components are tightly coupled, making it difficult to incorporate alternative reducers. Previously, SQLancer used C-Reduce, which required specifying the test oracle in a script.

To address these limitations, this project will introduce a flexible interface that allows different test reducers to be easily integrated and configured. This will enable SQLancer to support a wider range of database engines while allowing users to switch between reduction strategies as needed. Additionally, the project will refine both the Delta Debugging (DD) and AST-Based Reducer by incorporating Hierarchical Delta Debugging (HDD) as a preprocessing step. This will enable an initial hierarchical grouping of test cases to simplify the input space before applying both DD and AST-based reductions, improving the efficiency and effectiveness of the bug-reduction process.

- **Objectives**:
    - Develop a modular interface for integrating external reducers.
    - Improve SQLancer’s existing AST-based reduction and DD with HDD preprocessing.
    - Enable seamless integration of reducers like C-Reduce and Perses.
- **Required Skills**: Strong Java and SQL skills are essential and experience with using Git.
- **Expected size**: Either 175 or 350 hour
- **Difficulty**: Medium
- **Expected Outcome**: A flexible and efficient test reduction system in SQLancer, enabling easy integration of external reducers and improving both DD and AST-based reductions through Hierarchical Delta Debugging (HDD).
- **Potential mentor**: [@kabilanma](https://github.com/KabilanMA)

Additional links:
* Using C-Reduce with SQLancer: https://www.youtube.com/watch?v=vkfdYyn40Qw
* HDD: https://users.cs.northwestern.edu/~robby/courses/395-495-2009-fall/hdd.pdf
* C-Reduce: https://github.com/csmith-project/creduce
* Perses: https://github.com/uw-pluverse/perses
* DD: https://www.debuggingbook.org/html/DeltaDebugger.html
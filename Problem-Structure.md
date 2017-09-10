## Basic Problem

Upload a `*.tar.gz` archive which contains the following file structure:
```
problem_name
├── meta.json
├── prob.md
├── checker.cpp (optional)
└── testdata
    ├── 01.in
    ├── 01.out
    ├── 02.in
    ├── 02.out
    └── (more testdata)
```
#### meta.json
This contains the metadata of the problem. The following is a simple example.
```json
{
  "name": "A + B Problem",
  "timeLimit": 1,
  "hasSpecialJudge": false,
  "testdata": [
    { "points": 100, "tests": ["01"] }
  ]
}
```

#### prob.md
This contains the problem description. Though you can put anything in it, typically it contains
the sections "Problem Description", "Input", "Output", "Sample Input", "Sample Output", "Hints"(optional).
The following is an example.
```md
## Problem Description
## Input
## Output
## Sample Input
## Sample Output
## Hints
```

#### testdata
This directory contains all input-output pairs that the submissions will be tested with.

#### checker.cpp (optional)
You can also provide a customized checker program. We use [MikeMirzayanov/testlib](https://github.com/MikeMirzayanov/testlib) to write our checker function. To write your own checker function, refer to the github page or our [default checker](https://github.com/tzupengwang/adajudge/blob/master/src/server/cfiles/default_checker.cpp).
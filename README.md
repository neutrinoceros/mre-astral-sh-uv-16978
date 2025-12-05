This is a MRE repo for https://github.com/astral-sh/uv/issues/16978

# Position of the problem
Requesting to create a dependency cycle that involves the project itself, and is unsolvable because the project's version number is broken somehow, and as of `uv==0.9.15`, produces
a less-than-helpful error message that never mentions the broken version at all.

# Methodology
I'm using `rlic` (a personal project) to demonstrate this because it conveniently has exactly
one run time dependency (numpy), and the project pretends to *be* numpy, so I can easily
simulate the problematic situation by mocking a simple graph consisting of a single
1<->1 cycle.

I chose to stay close to the real-life situation where this problem was encountered by using
`dynamic = ["version"]` in the project metadata, but note that using `version = "0.0.0"`
instead is exactly equivalent as far as the error message is concerned. Maybe it shouldn't be,
but that would be a second-order goal.

# Reprod
```
❯ uv add rlic                                                       
  × No solution found when resolving dependencies:
  ╰─▶ Because only the following versions of rlic are available:
          rlic==0.1.0
          rlic==0.1.1
          rlic==0.1.2
          rlic==0.2.0
          rlic==0.2.1
          rlic==0.2.2
          rlic==0.3.0
          rlic==0.3.1
          rlic==0.3.2
          rlic==0.3.3
          rlic==0.3.4
          rlic==0.4.0
          rlic==0.5.0
          rlic==0.5.1
          rlic==0.5.2
          rlic==0.5.3
      and rlic==0.1.0 depends on your project, we can conclude that rlic<0.1.1 depends on your project.
      And because rlic>=0.1.1,<=0.3.4 depends on your project and rlic==0.5.2 was yanked (reason:
      Produced incorrect results with some build-time configuration, affecting macos-x86_64 wheels), we
      can conclude that all of:
          rlic<0.4.0
          rlic>0.5.1,<0.5.3
      depend on your project.
      And because your project depends on rlic and all of:
          rlic>=0.4.0,<=0.5.1
          rlic>=0.5.3
      depend on your project, we can conclude that your project's requirements are unsatisfiable.

      hint: The package `rlic` depends on the package `numpy` but the name is shadowed by your project.
      Consider changing the name of the project.
  help: If you want to add the package regardless of the failed resolution, provide the `--frozen` flag
        to skip locking and syncing.
```

note that the last hint
```
      hint: The package `rlic` depends on the package `numpy` but the name is shadowed by your project.
      Consider changing the name of the project.
```
is absolutely correct in the context of this simulation, but I find that it also shows up
in a real-life case where the project is actually the dev version of the dependency, so
I think it can be disregarded for the sake of the experiment.

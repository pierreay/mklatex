# TODO

> [!CAUTION]
> [2026-11-28] At this date, this is not planned in near future but is kept here for reference.

## Refactoring

- [ ] Refactor CLI by using dedicated scripts in `bin/` (to be added in `$PATH`) and providing autocompletion.
- [ ] Separate the Dockerfile into another project
    - `mklatex` would be only a build system using the local environment
    - The Docker images would install and allows to use any other build system
    - Implement a wrapper Bash script that will execute its arguments as commands inside the Docker container to use it transparantly

## Features

- [ ] Add support of `tikzplotlib`? See:
  - [Create publication ready figures with Matplotlib and TikZ - Martin’s blog](https://blog.martisak.se/2019/09/29/publication_ready_figures/).
- [ ] Add support of `svg`? LaTeX package provides an `includeinkscape` option. Better integration? See:
  - [svg](https://mirrors.ircam.fr/pub/CTAN/graphics/svg/doc/svg.pdf)
- [ ] Add support of `svg-inkscape`? LaTeX package handle automatic Inkscape export and dependency management. The only missing option is layered export. See:
  - [svg-inkscape](https://www.ctan.org/pkg/svg-inkscape) 
- [ ] Add support of a Vim interface that would allows opening managed files with `gf` (*e.g.*, figures with `\inputinkscape`)
  1. Execute `set path+=src/gfx/inkscape`
  2. Create a function that will strip ScapeX fragments (`[@.*].pdf`) and substitute the `.pdf_tex` with `.svg`

## Rewrite

- [ ] Next generation rewrite
	- Rewrite Bash part in Python
	- Rewrite GNU Make part in SCons

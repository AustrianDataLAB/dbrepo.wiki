## Linkliste

* a value proposition -> 
[ADLS-DBRepo-DatabaseRepository-010623-1424-90.pdf](https://github.com/AustrianDataLAB/dbrepo/files/11625118/ADLS-DBRepo-DatabaseRepository-010623-1424-90.pdf)

* a target audience -> academic organizations with data-intensive research units that need a repository for databases
* a 60 seconds TL;DR what your startup does and why anyone should care (in the main Readme) -> [README.md](https://github.com/AustrianDataLAB/dbrepo#readme)
* one released artifact -> [dbrepo-helm](https://github.com/AustrianDataLAB/dbrepo/pkgs/container/dbrepo%2Fdbrepo-helm)
* one Dockerfile (or equivalent recipe) -> [Dockerfile](https://hub.docker.com/r/dbrepo/ui/tags?page=1&name=latest)
* one meaningful (unit or integration) CI test -> [.gitlab-ci.yml](https://gitlab.phaidra.org/fair-data-austria-db-repository/fda-services/-/blob/k8s/feature/multi-stage-builds/.gitlab-ci.yml)
* no critical vulnerabilities -> [Trivy](https://gitlab.phaidra.org/fair-data-austria-db-repository/fda-services/-/jobs/46619)
* one repo with your team -> [Gitlab](https://gitlab.phaidra.org/fair-data-austria-db-repository/fda-services) [Github](https://github.com/AustrianDataLAB/dbrepo)
* everyone's commits are signed on the relevant branches [Git history](https://github.com/AustrianDataLAB/dbrepo/commits/helm/ui-test)
* a license [Apache 2](https://github.com/AustrianDataLAB/dbrepo/blob/main/LICENSE)
* at least three decision records (e.g. ADRs) [ADR-0](https://github.com/AustrianDataLAB/dbrepo/wiki/ADR-0) [ADR-1](https://github.com/AustrianDataLAB/dbrepo/wiki/ADR-1) [ADR-2](https://github.com/AustrianDataLAB/dbrepo/wiki/ADR-2)
* a versioning scheme (how do you increment versions) []()
* a CD pipeline that can be triggered manually
* a package (e.g. a Helm Chart)
* a Readme that explains how to use it
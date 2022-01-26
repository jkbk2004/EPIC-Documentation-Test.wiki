AUS-build-test Run Status:

+------------------------------+------------+----------+----------+
| 1) None-container                                               |
+==============================+============+==========+==========+
|                              | hpc-stack  | SRW      | MRW      |
| Orion                        | intel      | intel    | intel    |
| Cheyenne                     |            |          |          |
| AWS                          | gnu-9.3    | gnu-9.3  | gnu-9.3  |
| GC                           |            |          |          |
| Azure                        |            |          |          |
| Ubuntu20.04                  | gnu-9.3    |          |          |
| MacOS                        |            |          |          |
|                              |            |          |          |
| 2) hpc-satck from container  |            |          |          |
|                              | SRW        | MRW      |          |
| Orion                        | intel      |          |          |
| Cheyenne                     |            |          |          |
| AWS                          |            |          |          |
| GC                           |            |          |          |
| Azure                        |            |          |          |
| Ubuntu20.04                  |            |          |          |
| MacOS                        |            |          |          |
+------------------------------+------------+----------+----------+






Need to update but a quick collection of technical tips!
(just start working on a feature branch and commit back the change to the branch. Some useful git commands will follow for additional jobs: forking, create new branch, etc.)

1. git clone -b feature/srw-docker-v1.0.1 https://github.com/jkbk2004/ufs-srweather-app

   cd path to file to work
   modify file

2. check status and branch name again

   git status

   git branch

3. commit the change to the feature branch

   git add -A

   git commit -m"description of change"

   git push origin feature/srw-docker-v1.0.1


4. sphinx usage:

   https://github.com/jkbk2004/ufs-srweather-app/tree/develop/docs/UsersGuide

   https://github.com/jkbk2004/ufs-srweather-app/blob/develop/docs/UsersGuide/README




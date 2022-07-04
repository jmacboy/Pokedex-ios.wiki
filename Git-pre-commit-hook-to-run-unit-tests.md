# PRE-COMMIT HOOK
As you realize there is a new folder called hooks in the root of the project. It contains two bash scripts, the first one called _install-hooks.bash_ and the second one is the _pre-commit.bash_ with should be executed by git before we commit anything.

## Requisites
Before setup the pre-commit hook is necessary to have been selected any signing team account, as the example follows:

![Captura de Pantalla 2022-07-04 a la(s) 17 50 37](https://user-images.githubusercontent.com/20176876/177219451-6a87805e-ecb8-40e6-8bfc-bfb5cb6773d7.png)

## Setup

At first is necessary to make these files executables, so we should open a terminal and move us inside the hook folder and run:
> `chmod +x install-hooks.bash pre-commit.bash`

Finally, once we run the command above we need to run the _install-hooks.bash_ script which will generate a linked file in the  _.git/hooks_ folder named _pre-commit_ that will point to the _pre-commit.bash_, so if we need to change the _pre-commit_ script we just need to modify _pre-commit.bash_ file.



# PRE-COMMIT HOOK
As you notice there is a new folder called hooks in the root of the project. It contains two bash scripts, the first one called _install-hooks.bash_ and the second one is the _pre-commit.bash_ which needs to be executed by git before we commit anything.

* **pre-commit.bash** contains the next code:
```
#!/bin/bash
 echo “------------ Running pre-commit hook------------”
 xcodebuild -quiet -project Pokedex_ios.xcodeproj -scheme "Pokedex_ios" -destination 'platform=iOS Simulator,name=iPhone 13 Pro,OS=15.5' test
 if [ $? -ne 0 ]; then
  echo “------------TESTS MUST PASS BEFORE COMMIT!!!------------”
  exit 1
 fi
```
Note: you can use -workspace and YourWorkspace.xcworkspace instead of project if you’re using a workspace.

## Requisites
Before setup the pre-commit hook you need to have selected any signing team account, as the example follows:

![Captura de Pantalla 2022-07-04 a la(s) 17 50 37](https://user-images.githubusercontent.com/20176876/177219451-6a87805e-ecb8-40e6-8bfc-bfb5cb6773d7.png)

## Setup

At first is necessary to make these files executables, so open a terminal and move to the hook folder and run:
> `chmod +x install-hooks.bash pre-commit.bash`

Finally once we run the above command we need to run the _install-hooks.bash_ script which will generate a linked file in the  _.git/hooks_ folder called _pre-commit_ which will point to _pre-commit.bash_, so if we need to change the _pre-commit_ script we just need to modify _pre-commit.bash_ file.



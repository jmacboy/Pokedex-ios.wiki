## Installing
First we have to install Swiftlint via Pods adding the following line to

```
pod 'SwiftLint'
```

Once installed, we need to add the script to the *pre-commit.bash* file. This file is located at the Root directory, inside **hooks** folder.

The script to be used is:

```bash
SWIFT_LINT=./Pods/SwiftLint/swiftlint

if [[ -e "${SWIFT_LINT}" ]]; then
    # Export files in SCRIPT_INPUT_FILE_$count to lint against later
    count=0
    while IFS= read -r file_path; do
        export SCRIPT_INPUT_FILE_$count="$file_path"
        count=$((count + 1))
    done < <(git diff --name-only --cached --diff-filter=d | grep ".swift$")
    export SCRIPT_INPUT_FILE_COUNT=$count

    if [ "$count" -eq 0 ]; then
        echo "No files to lint!"
        exit 0
    fi

    echo "Found $count lintable files! Linting now.."
    $SWIFT_LINT --use-script-input-files --strict --config .swiftlint.yml
    RESULT=$? # swiftline exit value is number of errors

    if [ $RESULT -eq 0 ]; then
        echo "🎉  Well done. No violation."
    fi
    exit $RESULT
else
    echo "⚠️  WARNING: SwiftLint not found in $SWIFT_LINT"
    echo "⚠️  You might want to edit /hooks/pre-commit to locate your swiftlint"
    exit 0
fi
```

We will add this script after the test's script.

This script will need a configuration file for lint rules, it is located in the Root of the project called *.swiftlint.yml*

And a final step is to set Xcode command line, so all the scripts will work.
Go to Xcode->Preferences

![image](https://user-images.githubusercontent.com/26168855/177354002-911bc485-49ae-4ce4-af0d-81fb3b0cf0a8.png)

In the Location tab, set the Xcode Command Line Tool

![image](https://user-images.githubusercontent.com/26168855/177354432-6bf01f9b-cfbb-4e29-8745-c30ec9fc93a8.png)

Once everything is set, we have to update git pre-commit hook to make it work using this command line

```
./hooks/install-hooks.bash
```

## Setting Xcode to show all error at Build Phase (Optional)

We have to add a new Script Phase using, and name it as we want. In this case **SwiftLint**

![image](https://user-images.githubusercontent.com/26168855/177355495-5b23e404-ea70-4885-baff-81c8d4a30ece.png)

Move it before Compile Sources

![image](https://user-images.githubusercontent.com/26168855/177355381-8951e825-c6ee-4a18-81c4-047565c4c907.png)

And add a script line inside

![image](https://user-images.githubusercontent.com/26168855/177355869-dc480372-9511-44d8-87e8-2d6c7bc30aa8.png)

After that, every time Xcode builds the app will stop showing all lint errors in the project.
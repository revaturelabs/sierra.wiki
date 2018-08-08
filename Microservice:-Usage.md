# Usage

## Running Sierra for Microservices

To run Sierra for Microservices, you should first create a Sierrafile that describes how your services should be configured. Then [download the latest release of Sierra for Microservices](https://github.com/revaturelabs/sierra/releases). You can then run the program executable directly by passing your Sierrafile to it, no extra setup required.

```bash
# For Windows
$ ./sierra.exe --file Sierrafile --out template.yml

# For Linux
$ ./sierra --file Sierrafile --out template.yml
```
If you do not trust pre-compiled executable files, you can run the code directly if you have Python installed.

```bash
# Or download a zip
$ git clone https://github.com/revaturelabs/sierra.git

# Move into the Sierra for Microservices folder
$ cd sierra/microservices

# Install pipenv
$ pip install pipenv

# Setup the Python virtual environment
$ pipenv install

# Run the code
$ pipenv run python -m sierra --file Sierrafile --out template.yml
```

## Launching the CloudFormation template

In order to use the generated template, you will need permissions to use CloudFormation on an AWS account.


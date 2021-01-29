Here are few things that can go wrong:

- The SSH_KEY_NAME in the config.py file contains the name of the key pair used to access AWS. This field is the name of the file with the `.pem` extension (`SSH_KEY_NAME = "MyKeyPair.pem"`). The same name is used in the fleet configuration file (e.g. exampleFleet.json) but without using the `.pem` extension (`"KeyName": "MyKeyPair"`).

- Avoid using web-browser to create folders directly on S3 site console.aws.amazon.com/s3/. This would result in inaccessible folders for the script.

- Make sure if you are grouping based on multiple variables there are no spaces between them in your listing- ie "Metadata_Plate=Plate1,Metadata_Well=A01" is correct, "Metadata_Plate=Plate1, Metadata_Well=A01" is incorrect.

## prerequisites
- Working Scylla with Alternator Enabled

## Install


### install pip, Boto on CentOS / Fedora/ RHEL

```
sudo yum install epel-release
sudo yum -y install python-pip
sudo pip install --upgrade pip
sudo pip install boto3
```


Source: https://boto3.amazonaws.com/v1/documentation/api/latest/guide/quickstart.html

* edit AWS config file `~/.aws/config`
```
[default]
region = us-east-1
aws_access_key_id=foo
aws_secret_access_key=bar
```

### Install AWS CLI

* `pip install --upgrade --user awscli`
* validate aws cli install 

Source: https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html

```
$ aws --version
aws-cli/1.16.208 Python/2.7.5 Linux/5.2.4-1.el7.elrepo.x86_64 botocore/1.12.198
```

### Using AWS CLI with Scylla Alternator

```
aws  --endpoint-url 'http://scylla-ip:8000' dynamodb create-table --table-name usertable1 --attribute-definitions AttributeName=key,AttributeType=S --key-schema AttributeName=key,KeyTy\
pe=HASH
{
    "TableDescription": {
        "AttributeDefinitions": [
            {
                "AttributeName": "key",
                "AttributeType": "S"
            }
        ],
        "TableName": "usertable1",
        "TableStatus": "ACTIVE",
        "TableId": "69c67b80-b303-11e9-96f0-000000000000",
        "KeySchema": [
            {
                "KeyType": "HASH",
                "AttributeName": "key"
            }
        ],
        "CreationDateTime": 1564516285
    }
}

```
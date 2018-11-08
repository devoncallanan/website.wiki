# AWS
make and EC2 instance and and RDS with mysql
make sure the rds and ec2 are in the same vpc and have security groups that let them talk

## Install git and node
git

`sudo yum install git`

node

`curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.32.0/install.sh | bash`

`nvm install 8.12.0`

## make config file from templates

* server/datasources.json.template -> server/datasources.json
* server/config.json.template -> server/config.json

## install project dependencies 
`npm install`

## build project
`npm run build`

## start app
`node .`
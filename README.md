James dockeriinstance Terraform Module


provider "aws" {
  region = "us-east-1"
}

module "docker_instance" {
    source = "<jamesackies>/docker-instance/aws"
    key_name = "clarusway"
}
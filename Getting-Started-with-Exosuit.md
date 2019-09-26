## Prerequisites

Since Exosuit is designed specifically for AWS, you'll need an AWS account in order to use Exosuit. You'll also need to have the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html) installed and configured.

## Installation

To install Exosuit, just clone the repo and `cd` into the `exosuit` directory.

```
$ git clone https://github.com/jasonswett/exosuit.git
$ cd exosuit
```

## Usage

The only thing Exosuit can do as of this writing is launch an EC2 instance for you and let you SSH into it. There are plans for it to do much more (e.g. deploy a Rails application with one command) but this is all for right now.

### Launching an EC2 instance

You can launch an EC2 instance by using the `launch` command:
```
$ bin/exo launch
```

The `launch` command will create a new keypair for you inside the `~/.ssh` and associate that keypair with your new EC2 instance.

Within a few seconds, your EC2 instance will be ready.

### Listing your EC2 instances

You can check on your EC2 instance by running the `dns` command, which will list the public DNS names for any running EC2 instances you have.

```
$ bin/exo dns
```

### SSHing into your EC2 instances

You can SSH into an EC2 instance by running the `ssh` command. Right now, Exosuit will stupidly SSH into whatever the first instance is that's listed under `bin/exo dns`. Soon this will be changed so you can select which instance to SSH into.

```
$ bin/exo ssh
```

## Getting help

If you run the `bin/exo` command, you'll see some help output, which will look something like this:

```
Usage:
  exo [command]

These are the commands you can use:
  launch                 Launch a new EC2 instance
  describe-instances     Alias for aws ec2 describe-instances
  dns                    List public DNS names for all EC2 instances
  ssh                    SSH into one of your EC2 instances 
```

You can also get help by opening an issue on this repo.
## Prerequisites

Since Exosuit is designed specifically for AWS, you'll need an AWS account in order to use Exosuit. You'll also need to have the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html) installed and configured.

## Installation

To install Exosuit, just clone the repo, `cd` into the `exosuit` directory and `bundle install`.

```
$ git clone https://github.com/jasonswett/exosuit.git
$ cd exosuit
$ bundle install
```

## Usage

As of this writing Exosuit can:

- Launch EC2 instances
- Terminate EC2 instances
- List EC2 instances
- SSH into EC2 instances

Exosuit does not yet do anything to do with installing Rails, although that of course is in the plans.

### Launching an EC2 instance

You can launch an EC2 instance by using the `launch` command:
```
$ bin/exo launch
```

The `launch` command will create a new key pair for you (unless one already exists) inside the `~/.ssh` and associate that keypair with your new EC2 instance.

Within a few seconds, your EC2 instance will be ready and Exosuit will show you the public DNS for that instance.

### Listing your EC2 instances

You can check on your EC2 instance by running the `instances` command, which will list the public DNS names for any running EC2 instances you have.

```
$ bin/exo instances
```

To see all your instances, not just running instances, use `instances:all`:

```
$ bin/exo instances:all
```

### SSHing into your EC2 instances

You can SSH into an EC2 instance by running the `ssh` command. You will be given a prompt to select which instances to SSH into.

```
$ bin/exo ssh
```

## Terminating an EC2 instance

To terminate an instance, run:

```
$ bin/exo terminate
```

You will be given a prompt of all your running instances. You can select any number of instances to terminate.

## Getting help

If you run the `bin/exo` command, you'll see some help output, which will look something like this:

```
Usage:
  exo [command]

These are the commands you can use:
  launch                 Launch a new EC2 instance
  terminate              Terminate an EC2 instance
  instances              Show a summary of all running EC2 instances
  instances:all          Show a summary of EC2 instances (all states)
  dns                    List public DNS names for all EC2 instances
  ssh                    SSH into an EC2 instance
```

You can also get help by opening an issue on this repo.
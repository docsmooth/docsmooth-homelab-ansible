# docsmooth-homelab-ansible
Ansible playbooks for manging the home lab

A lot of this uses dynamic calls from BeyondTrust secrets_safe plugin to do auto management, 
Since I have hosts in multiple security zones and authorization zones.

# Playbook structure

## password-safe.yml

This is a reusable role that calls into BeyondTrust Password Safe to build a dynamic list
of hosts to connect to. You start with a normal inventory group, but we pull ALL of the connection
information from Password Safe, and rewrite to work on the dynamic inventory instead.
The resulting group is called "pwshosts" which you can then act on in other plays.

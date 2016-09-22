# SSH AUTH Issues: such as
"default: Warning: Authentication failure. Retrying"

1. Manually SSH into your machine
2. Use vagrant ssh-config to get the login details and use them
3. Typically the ssh setup is ssh 127.0.0.1 -p2222 -lvagrant 
4. Using tail watch the secure 'tail -f /var/log/secure'
5. Usually you will see a warning on a file permission issue that most likely is coming from your guest machine
6. Make sure that permissions on your guest vm .ssh folder are correct

> chmod g-w /home/vagrant && chmod 700 /home/vagrant/.ssh && chmod 600 /home/vagrant/.ssh/authorized_keys

If you’re running into this issue in Vagrant 1.8.5, you can apply this patch: https://github.com/mitchellh/vagrant/issues/7610
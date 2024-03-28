# You can use this command
    sudo bench setup production <OS username>


# If Didn't work then execute these commands

## First: thing is to install Supervisor

    sudo apt-get -y install supervisor

## Second: Edit Supervisor Config

* edit the supervisord config file: 

      sudo nano /etc/supervisor/supervisord.conf

* add this file below `chmod=0700`: 

      chown= yourfrappeusername:yourfrappeusername

and replace yourfrappeusername with actual one.

#### note: if you installed bench with user other then `frappe` then add `[group:frappe]` after `chown= yourfrappeusername:yourfrappeusername`

## Third: restart Supervisor
      sudo -A systemctl restart supervisor

> now supervisor can be used inside your frappe bench and you can use the command `bench restart` without errors
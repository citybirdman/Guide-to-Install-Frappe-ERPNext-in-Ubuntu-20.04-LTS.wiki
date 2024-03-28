# First: allow requests to ports 22,25,143,80,443,3306,3022,8000 from firewall
    sudo ufw allow 22,25,143,80,443,3306,3022,8000/tcp
### If the Firewall status is inactive use this command
    sudo ufw enable

# second install supervisor, follow this [documentation](https://github.com/citybirdman/Guide-to-Install-Frappe-ERPNext-in-Ubuntu-20.04-LTS/wiki/Deal-With-Supervisor-and-Frappe-Restart)

# install nginx
    sudo bench install nginx

# Set nginx port to 80

    bench set-nginx-port [site-name] [port]

# restart nginx 
    sudo systemctl reload nginx
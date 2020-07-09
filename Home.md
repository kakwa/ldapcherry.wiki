Welcome to the ldapcherry wiki!

# Installation 

## Alpine 

```
apk update
apk add git

git clone https://github.com/kakwa/ldapcherry && cd ldapcherry

export SYSCONFDIR=/etc
export DATAROOTDIR=/usr/share/

apk add python3
apk add build-base
apk add openldap-dev

python3 setup.py install

vi /etc/ldapcherry/ldapcherry.ini
vi /etc/ldapcherry/roles.yml
vi /etc/ldapcherry/attributes.yml
```
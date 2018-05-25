Welcome to the ordia wiki!

## Updates for wmflabs

Login to login.tools.wmflabs.org

```
become ordia
source ~/www/python/venv/bin/activate
cd ~/www/python/ordia ; git pull
pip install -rrequirements.txt
webservice2 uwsgi-python restart  # Wait and pray
tail -f ~/uwsgi.log  # look at web log
```
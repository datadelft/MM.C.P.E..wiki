This is a small start script to run the exporter 24/7 and keep it updated on restarts. It also installs all requirements.

To install the MM.C.P.E. use this command only once:
`git clone https://github.com/datadelft/MM.C.P.E..git`

Make sure Screen is installed (ie `sudo apt-get install screen` or `sudo yum install screen`)
Then write a start-script with the contents below and `chmod +x startscript` to make it executable 

```
cd MM.C.P.E.
git fetch origin
git pull origin master
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
screen -S mm_export streamlit run main.py
```


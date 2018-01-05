Tested on kali linux 2.0 && ubuntu 16.04
# Installation
```bash
git clone https://github.com/n1nj4sec/pupy.git pupy
cd pupy
git submodule init
git submodule update
pip install -r pupy/requirements.txt
wget https://github.com/n1nj4sec/pupy/releases/download/latest/payload_templates.txz
tar xvf payload_templates.txz && mv payload_templates/* pupy/payload_templates/ && rm payload_templates.txz && rm -r payload_templates
```

# Installation without GUI (IE Ubuntu Server)

Remove ```pyautogui``` from requirements.txt before the ```pip install -r pupy/requirements.txt``` command.

Some modules may not work if installed on a headless server


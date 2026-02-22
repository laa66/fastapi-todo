How to run:

sudo apt update && sudo apt install python3 python3-venv python3-pip -y

```bash
python3 -m venv venv
source venv/bin/activate

pip install --upgrade pip
pip install fastapi uvicorn[standard]

uvicorn main:app --reload --host 127.0.0.1 --port 8000
```
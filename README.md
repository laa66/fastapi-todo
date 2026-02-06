How to run:

python3 -m venv venv
source venv/bin/activate

pip install --upgrade pip
pip install fastapi uvicorn[standard]

uvicorn main:app --reload --host 127.0.0.1 --port 8000
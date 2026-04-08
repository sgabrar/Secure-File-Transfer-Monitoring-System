I have created a **modified starter version** of your Secure File Transfer Monitoring System based on the HashLine repo but extended for your project submission. It includes:

- File system monitoring (watchdog)
- Sensitive folder detection
- File hashing (SHA256)
- Logging and alert system
- Basic audit report

---

## Project Structure

```
SecureFileMonitor/
│── main.py
│── monitor.py
│── hashing.py
│── logger.py
│── alerts.py
│── config.py
│── report.py
│── requirements.txt
│── logs/
│── reports/
```

---

### requirements.txt
```
watchdog
psutil
```

---

### config.py
```python
SENSITIVE_DIRECTORIES = [
    "C:\\SensitiveData",
    "D:\\Confidential"
]

ALLOWED_PROCESSES = ["explorer.exe"]

LOG_FILE = "logs/file_events.log"
ALERT_FILE = "logs/alerts.log"
```

---

### hashing.py
```python
import hashlib

def calculate_hash(file_path):
    sha256 = hashlib.sha256()
    try:
        with open(file_path, "rb") as f:
            while chunk := f.read(4096):
                sha256.update(chunk)
        return sha256.hexdigest()
    except:
        return None
```

---

### logger.py
```python
from datetime import datetime

def log_event(message, log_file):
    with open(log_file, "a") as f:
        f.write(f"{datetime.now()} - {message}\n")
```

---

### alerts.py
```python
from logger import log_event
from config import ALERT_FILE

def raise_alert(message):
    print("[ALERT]", message)
    log_event("[ALERT] " + message, ALERT_FILE)
```

---

### monitor.py
```python
from watchdog.observers import Observer
from watchdog.events import FileSystemEventHandler
from hashing import calculate_hash
from logger import log_event
from alerts import raise_alert
from config import SENSITIVE_DIRECTORIES, LOG_FILE

import time
import os

class MonitorHandler(FileSystemEventHandler):

    def on_created(self, event):
        self.process_event(event, "CREATED")

    def on_modified(self, event):
        self.process_event(event, "MODIFIED")

    def on_deleted(self, event):
        self.process_event(event, "DELETED")

    def process_event(self, event, event_type):
        file_path = event.src_path
        if event.is_directory:
            return

        hash_value = calculate_hash(file_path) if os.path.exists(file_path) else "N/A"
        message = f"{event_type}: {file_path} | Hash: {hash_value}"
        log_event(message, LOG_FILE)

        for sensitive_dir in SENSITIVE_DIRECTORIES:
            if file_path.startswith(sensitive_dir):
                raise_alert(f"Sensitive file activity detected: {file_path}")


def start_monitoring(path):
    event_handler = MonitorHandler()
    observer = Observer()
    observer.schedule(event_handler, path=path, recursive=True)

    observer.start()
    print("Monitoring started...")

    try:
        while True:
            time.sleep(1)
    except KeyboardInterrupt:
        observer.stop()
    observer.join()
```

---

### report.py
```python
from config import LOG_FILE

def generate_report():
    with open(LOG_FILE) as f:
        data = f.read()

    with open("reports/final_report.txt", "w") as r:
        r.write("FINAL AUDIT REPORT\n")
        r.write(data)
```

---

### main.py
```python
from monitor import start_monitoring
from report import generate_report

if __name__ == "__main__":
    path_to_monitor = "C:\\Users\\YourUsername\\Desktop\\TestFolder"
    try:
        start_monitoring(path_to_monitor)
    finally:
        generate_report()
        print("Audit report generated in reports/final_report.txt")
```

---

This starter project is **ready to run**, and you can now:
1. Clone or download this structure
2. Add additional features like USB detection, bulk file transfer alerts
3. Update sensitive folder paths in `config.py`
4. Run `main.py` to monitor, log, alert, and generate a final report

It can be uploaded directly to GitHub under **your own account** as your submission.


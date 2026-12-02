# 🔌 Plugin Log Analyzer

A lightweight, *plugin-based log analysis engine* written in Python. Drop a new detector file into the plugins/ folder and it is picked up automatically, with no changes to the core code.



![Python](https://img.shields.io/badge/python-3.10%2B-blue)




![Status](https://img.shields.io/badge/status-active-brightgreen)



---

## ✨ Features

- *Dynamic plugin loading*: plugins are discovered and imported at runtime using importlib
- *Zero core changes*: add a detector by adding one file
- *Fault tolerant*: a broken plugin is reported and skipped, the rest keep running
- *Structured output*: findings saved as JSON with line number, plugin name, timestamp and severity
- *Severity summary*: instant console summary after every run
- *No external dependencies* for the core engine (standard library only)

---

## 🏗️ Architecture


            ┌──────────────────┐
            │  log_analyzer.py │   reads logs, runs plugins, writes report
            └────────┬─────────┘
                     │ uses
            ┌────────▼─────────┐
            │ plugin_loader.py │   finds and loads *_analyzer.py files
            └────────┬─────────┘
                     │ loads
   ┌─────────────────▼──────────────────┐
   │ plugins/                           │
   │  ├─ failed_login_analyzer.py       │
   │  ├─ error_pattern_analyzer.py      │
   │  └─ custom_analyzer.py             │
   └────────────────────────────────────┘


### How loading works

python
spec   = importlib.util.spec_from_file_location(name, path)  # describe the file
module = importlib.util.module_from_spec(spec)               # create empty module
spec.loader.exec_module(module)                              # run file, fill module
plugin = module.get_plugin()                                 # create plugin object


Every line of every log file is passed to every loaded plugin via plugin.analyze(line).

---

## 📁 Project Structure


plugin-log-analyzer/
├── log_analyzer.py        # main engine
├── plugin_base.py         # base class / rules for plugins
├── plugin_loader.py       # dynamic plugin loader
├── plugins/               # detectors (add yours here)
│   ├── failed_login_analyzer.py
│   ├── error_pattern_analyzer.py
│   └── custom_analyzer.py
├── logs/
│   └── sample.log         # example input
└── output/
    └── report.json        # generated results


---

## 🚀 Getting Started

### Requirements
- Python 3.10+

### Run

bash
git clone https://github.com/farhadalizahid/plugin-log-analyzer.git
cd plugin-log-analyzer
mkdir -p output
python3 log_analyzer.py


> Run log_analyzer.py, not plugin_loader.py. The loader is used by the main engine automatically.

### Example output


=== Initializing Log Analysis Engine ===
[+] Loaded plugin: Failed Login Analyzer
[+] Loaded plugin: Error Pattern Analyzer
[+] Loaded plugin: Custom Analyzer

Total plugins loaded: 3

[*] Analyzing log file: logs/sample.log
[+] Analysis complete. Found 12 issues.
[+] Report saved to: output/report.json

=== Analysis Summary ===
HIGH: 5 findings
MEDIUM: 7 findings


---

## 🧩 Writing Your Own Plugin

1. Create a file in plugins/ whose name *ends with _analyzer.py*
2. Follow the rules in plugin_base.py
3. Include a get_plugin() function

python
# plugins/my_check_analyzer.py

class MyCheckAnalyzer:
    name = "My Check"

    def analyze(self, line):
        if "timeout" in line.lower():
            return {"message": line.strip(), "severity": "MEDIUM"}
        return None   # nothing found


def get_plugin():
    return MyCheckAnalyzer()


Run the analyzer again. Your plugin loads automatically.

---

## 📄 Report Format

output/report.json

json
[
  {
    "line_number": 14,
    "plugin": "Failed Login Analyzer",
    "timestamp": "2026-12-02T11:26:00",
    "severity": "HIGH"
  }
]


---

## 🔒 Security Note

The loader **executes every *_analyzer.py file** in plugins/. Only place code you trust there, and avoid running the tool as root when possible.

---

## 🗺️ Roadmap

- [ ] Command-line arguments for log file and output path
- [ ] Support for multiple log files and directories
- [ ] Plugin enable/disable config
- [ ] HTML report output
- [ ] Unit tests

---

## 🤝 Contributing

Pull requests are welcome. Add a plugin, open an issue, or suggest an improvement.

---

## 👤 Author

*Farhad Ali Zahid*

[

![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)

](https://www.linkedin.com/in/farhad-ali-zahid-99a846446)
[

![GitHub](https://img.shields.io/badge/GitHub-farhadalizahid-181717?logo=github&logoColor=white)

](https://github.com/farhadalizahid)

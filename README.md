# repotest

Hacker test

script CodeQL yml scan:
1. Trigger workflow
2. Expand matrix
3. Tạo analyze jobs
4. Boot Ubuntu VM
5. Clone repo
6. Download CodeQL
7. Parse/build source
8. Run QL queries
9. Generate SARIF
10. Upload findings
11. Destroy VM

**Bước expand matrix xảy ra trên backend orchestration của GitHub, trước khi VM/container runner được tạo.**
****Pipeline thực tế:****
GitHub receives event
   ↓
Parse workflow YAML
   ↓
Expand matrix
   ↓
Create concrete jobs
   ↓
Put jobs into queue
   ↓
Provision runners
   ↓
Execute jobs

2. GitHub có 2 phần kiến trúc
Control Plane

Chạy trên backend GitHub:

parse YAML
evaluate expressions
expand matrix
dependency graph
queue jobs
permissions
secrets policy
Data Plane

Là runner VM/container:

execute shell commands
run Docker
compile code
run CodeQL

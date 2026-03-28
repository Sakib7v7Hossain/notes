# 🐚 Bash Mastery Guide (DevOps Focus)

This guide teaches you ONLY what you need to become powerful in Bash for real-world tasks like:

* Automation
* Log handling
* CI/CD debugging
* Log rotation

---

# 1️⃣ BASICS (Must Know)

## Shebang

```bash
#!/bin/bash
```

## Variables

```bash
name="John"
echo "$name"
```

## User Input

```bash
read -p "Enter name: " name
```

---

# 2️⃣ WORKING WITH COMMANDS

## Run command

```bash
ls
```

## Save output

```bash
ls > file.txt
```

## Save output + errors

```bash
ls > file.txt 2>&1
```

## Show + save (IMPORTANT)

```bash
ls | tee file.txt
```

---

# 3️⃣ EXIT STATUS (CRITICAL)

```bash
echo $?
```

0 = success
non-zero = failure

## With pipes

```bash
${PIPESTATUS[0]}
```

---

# 4️⃣ CONDITIONS

```bash
if [ $a -gt $b ]; then
  echo "a is bigger"
else
  echo "b is bigger"
fi
```

## File check

```bash
if [ -f "file.txt" ]; then
```

## Directory check

```bash
if [ -d "dir" ]; then
```

---

# 5️⃣ LOOPS

## For loop

```bash
for i in {1..5}
do
  echo $i
done
```

## C-style loop

```bash
for ((i=1;i<=5;i++))
do
  echo $i
done
```

---

# 6️⃣ FUNCTIONS

```bash
my_func() {
  echo "Hello"
}

my_func
```

---

# 7️⃣ FILE & DIRECTORY MANAGEMENT

```bash
mkdir -p logs
rm file.txt
cp file1 file2
mv file1 file2
```

---

# 8️⃣ DATE & TIME

```bash
DATE=$(date +"%Y-%m-%d")
TIME=$(date +"%H-%M-%S")
```

---

# 9️⃣ REAL PROJECT: BUILD LOGGER

```bash
#!/bin/bash

DATE=$(date +"%Y-%m-%d")
TIME=$(date +"%H-%M-%S")

LOG_DIR="logs/$DATE"
mkdir -p "$LOG_DIR"

LOG_FILE="$LOG_DIR/build_$TIME.log"

# Run command
ls /wrongpath 2>&1 | tee "$LOG_FILE"

STATUS=${PIPESTATUS[0]}

if [ $STATUS -ne 0 ]; then
  echo "FAILED" >> "$LOG_FILE"
else
  echo "SUCCESS" >> "$LOG_FILE"
fi
```

---

# 🔟 LOG ROTATION (IMPORTANT)

## Delete logs older than 7 days

```bash
find logs/ -type f -name "*.log" -mtime +7 -delete
```

## Compress old logs

```bash
find logs/ -type f -name "*.log" -mtime +3 -exec gzip {} \;
```

## Keep only last 10 logs

```bash
ls -tp logs/ | grep -v '/$' | tail -n +11 | xargs -I {} rm -- logs/{}
```

---

# 1️⃣1️⃣ CRON JOB (AUTOMATION)

```bash
crontab -e
```

Example:

```bash
0 2 * * * /path/script.sh
```

---

# 1️⃣2️⃣ BEST PRACTICES

✔ Always use quotes:

```bash
"$var"
```

✔ Use meaningful names

✔ Check errors using exit codes

✔ Use functions for reuse

✔ Avoid hardcoding

---

# 🧠 FINAL MINDSET

Bash is NOT about memorizing.

Think:

* Run command
* Capture output
* Check result
* Take action

That’s it.

---

# 🚀 NEXT STEP

Once comfortable:

* Combine with Python
* Add Slack alerts
* Automate CI/CD debugging

You now have enough Bash to build real DevOps tools.

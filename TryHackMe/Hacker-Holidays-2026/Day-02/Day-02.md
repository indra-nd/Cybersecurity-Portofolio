# Day 2 - Room 404

## Scenario

![Byte Lotus](images/byte-lotus.png)

The Byte Lotus guest-experience platform was deployed in a hurry, unintentionally exposing its Git repository. The objective is to recover the application's source code and locate the hidden flag.


![Itinerary](images/itinerary.png)

## Skills Learned

- Web
- Directory Enumeration

---

## Investigation

### Hint

The concierge briefing suggests that more than just the website was deployed. This indicates that internal development files may be publicly accessible.

![room-404](images/room-404.png)

---

### Step 1 – Dump the Repository

Download the exposed repository using **git-dumper**.

```bash
~/.local/bin/git-dumper http://10.48.175.182:8080/.git dumped_repo
```

![step-01](images/step-01.png)

After the repository has been downloaded, inspect its contents.

```bash
cd dumped_repo
ls
```

Recovered files:

- `app.js`
- `index.html`
- `README.md`

---

### Step 2 – Find the Flag

Review the recovered source code and inspect the `README.md` file.

```bash
cat README.md
```

The challenge flag is located within the recovered repository.

![Step 2](images/step-02.png)

---

## Result

Successfully identified an exposed Git repository, dumped the application's source code using **git-dumper**, and recovered the challenge flag from the exposed repository.
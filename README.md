# Apache NiFi Crash Course for Beginners (NiFi 2.13)

Companion repo for the TechFramer **Apache NiFi crash course** on YouTube. It has everything you need to follow along: a Docker Compose file, sample order files and the finished flows.

You build an **Orders CSV router**. A CSV of shop orders lands in a folder. NiFi picks it up, tags it, splits the orders into **high-value** (above a threshold you can change) and **normal**, writes each group as **JSON**, and sends unreadable files to **errors**.

## What you need

- Docker Desktop (Mac / Windows) or Docker Engine + Compose (Linux): `docker compose version`
- About 1.2 GB of disk for the image. Pull it before you start: `docker pull apache/nifi:2.13.0`
- A browser (Chrome is shown in the video)
- No Java install: Java 21 is inside the image

## Start NiFi

```bash
git clone https://github.com/ersanilbagzai/nifi-crash-course.git
cd nifi-crash-course
docker compose up -d
docker compose logs -f nifi        # wait for "Started Server", then Ctrl+C
```

Open **https://localhost:8443/nifi**, accept the self-signed certificate warning, and log in:

| Username | Password |
|---|---|
| `admin` | `nifiCrashCourse2026` |

Stop with `docker compose stop` (your flow is kept). **`docker compose down` deletes the container and your flow with it.** Download the flow definition first.

## First-day errors

| You see | Why | Fix |
|---|---|---|
| `HTTP ERROR 400 Invalid SNI` | You opened `https://127.0.0.1:8443` | Use `https://localhost:8443/nifi` |
| Your password doesn't work | The password was shorter than 12 characters, so NiFi generated random ones (`ERROR: Password must be at least 12 characters`) | `docker logs nifi \| grep Generated`, or use a 12+ character password |
| `421 Invalid Port Requested` | The host port differs from 8443 | Keep `8443:8443`, or set `NIFI_WEB_PROXY_HOST` |
| A tutorial says `http://localhost:8080/nifi` | That is NiFi 1.x | NiFi 2 is HTTPS on 8443 with a login |
| Without Docker | NiFi 2 needs Java 21 | `bin/nifi.sh start` (Mac/Linux), `bin\nifi.cmd start` (Windows) |

## Folders

| On your laptop | Inside the container | Used for |
|---|---|---|
| `data/in/` | `/opt/nifi/data/in` | Drop CSV files here (GetFile picks them up and **deletes** them) |
| `data/out/` | `/opt/nifi/data/out` | PutFile writes `high_value/`, `normal/`, `errors/` |
| `sample-data/` | — | Files to copy into `data/in/` |

```bash
cp sample-data/orders_001.csv data/in/        # 4 orders: 1002 and 1004 are above 500
cp sample-data/orders_bad.csv data/in/        # amount "abc" -> errors/
cp sample-data/bulk/*.csv data/in/            # 10 files for the back pressure demo
ls -R data/out
```

## The flow, step by step

**Parameter Context `orders-params`** (bound to the "Orders Pipeline" process group):

| Parameter | Value |
|---|---|
| `input_dir` | `/opt/nifi/data/in` |
| `output_dir` | `/opt/nifi/data/out` |
| `high_value_threshold` | `500` (changed to `1000` in the video) |

| Processor | Name | Settings |
|---|---|---|
| GetFile | Pick up CSV | Input Directory `#{input_dir}`, File Filter `.*\.csv`, Polling Interval `5 sec`, Run Schedule `5 sec` |
| UpdateAttribute | Tag source | `source.system` = `shop-exports`, `ingested.at` = `${now():format('yyyy-MM-dd HH:mm:ss')}`, `filename` = `${filename:substringBeforeLast('.')}.json` |
| QueryRecord | Split by value | Record Reader: CSVReader, Record Writer: JsonRecordSetWriter (enable both), `high_value` = `SELECT * FROM FLOWFILE WHERE CAST(amount AS DOUBLE) > #{high_value_threshold}`, `normal` = `SELECT * FROM FLOWFILE WHERE CAST(amount AS DOUBLE) <= #{high_value_threshold}`, Include Zero Record FlowFiles `false`, auto-terminate `original` |
| PutFile ×3 | Write high_value / normal / errors | Directory `#{output_dir}/high_value` (`/normal`, `/errors`), Conflict Resolution `replace` |

Connections: `success` → Tag source → Split by value; `high_value`, `normal` and `failure` to the three PutFiles; both main PutFiles' `failure` → Write errors. Auto-terminate every other relationship.

- `${...}` is the **Expression Language**: it reads attributes and functions.
- `#{...}` reads **parameters**.

## Flows in this repo

| File | What it is |
|---|---|
| `flows/warmup.json` | Warm-up: GenerateFlowFile (5 sec, `hello NiFi`) → LogAttribute |
| `flows/orders-pipeline-ch14.json` | Orders Pipeline at the end of chapter 14 |
| `flows/orders-pipeline.json` | Finished Orders Pipeline (back pressure threshold 5 on *Pick up CSV → Tag source*) |

To load one: drag a **Process Group** onto the canvas, click the **upload** icon next to the name field, and choose the JSON. Then enable the two controller services (CSVReader, JsonRecordSetWriter) before you start the processors.

## Tags

| Tag | Use it to start at |
|---|---|
| `ch06-start` | Chapter 6: install (no flows) |
| `ch11-start` | Chapter 11: building the Orders Pipeline (warm-up flow included) |
| `ch15-start` | Chapter 15: back pressure, provenance, sharing |
| `final` | The finished course state |

```bash
git checkout ch11-start
```

## NiFi 1.x tutorial → NiFi 2

| Old (1.x) | NiFi 2 |
|---|---|
| Templates (XML) | Download / upload **flow definition** (JSON), or a Git registry client |
| Variables `${var}` in the variable registry | **Parameter Contexts** `#{param}` |
| `http://localhost:8080/nifi` | `https://localhost:8443/nifi` with a login |
| GetHTTP / PostHTTP | InvokeHTTP |
| GetKafka / PutKafka | ConsumeKafka / PublishKafka (Kafka3ConnectionService) |
| Java 8 / 11 | Java 21 |
| `run-nifi.bat` | `bin\nifi.cmd start` |

Full course (Udemy, NiFi 2): coming from TechFramer.

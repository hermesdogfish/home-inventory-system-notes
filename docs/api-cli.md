# API and CLI Guide

## API

Base URL when running locally:

```text
http://127.0.0.1:8000
```

Public tunnel currently points to the same app.

### Health

```bash
curl http://127.0.0.1:8000/api/health
```

### Create capture session defaults

```bash
curl -X POST http://127.0.0.1:8000/api/sessions \
  -H 'Content-Type: application/json' \
  -d '{"name":"Bedroom cleanout","origin_room":"Bedroom","default_location":"Basement shelf A","default_container":"B03"}'
```

### Add item/group with text only

```bash
curl -X POST http://127.0.0.1:8000/api/items \
  -F 'title=HDMI adapter pouch' \
  -F 'note=Cables for connecting laptop to TV' \
  -F 'container=B03' \
  -F 'location=Basement shelf A'
```

### Add item/group with images

```bash
curl -X POST http://127.0.0.1:8000/api/items \
  -F 'note=Black pouch with HDMI, USB-C, chargers' \
  -F 'container=B03' \
  -F 'location=Basement shelf A' \
  -F 'images=@/path/to/photo1.jpg' \
  -F 'images=@/path/to/photo2.jpg'
```

### Search

```bash
curl 'http://127.0.0.1:8000/api/search?q=connect%20laptop%20to%20TV'
```

### Analytics

```bash
curl http://127.0.0.1:8000/api/stats
```

## CLI

Run without install:

```bash
python -m inventory_app.cli --db data/inventory.sqlite3 session \
  --name 'Bedroom cleanout' \
  --origin-room Bedroom \
  --location 'Basement shelf A' \
  --container B03
```

Add item:

```bash
python -m inventory_app.cli --db data/inventory.sqlite3 add \
  --title 'HDMI adapter pouch' \
  --note 'Cables for connecting laptop to TV' \
  --container B03 \
  --location 'Basement shelf A' \
  --image /path/to/photo.jpg
```

Search:

```bash
python -m inventory_app.cli --db data/inventory.sqlite3 search 'connect laptop to TV'
```

Stats:

```bash
python -m inventory_app.cli --db data/inventory.sqlite3 stats
```

If installed with `pip install -e .`, use the shorter command:

```bash
inventory search 'connect laptop to TV'
```

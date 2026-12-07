# Frigate with Traefik, Cloudflare DNS and OpenVINO

This Compose setup runs Frigate 0.18 behind Traefik, which handles HTTPS with Let's Encrypt and the Cloudflare DNS challenge. Frigate uses the Intel GPU for object detection.

## Setup

On a Linux host with Docker Compose, copy the example files and fill in the local values.

```sh
cp .env.example .env
cp frigate.env.example frigate.env
chmod 600 .env frigate.env
mkdir -p traefik frigate/config/model_cache/yolov9 frigate/storage
touch traefik/acme.json
chmod 600 traefik/acme.json
```

- In `.env`, set the Frigate hostname, ACME email, Cloudflare DNS API token and Traefik Basic Auth entry. Generate the entry with `htpasswd -nB your-user` and keep it single-quoted in the file.
- In `frigate.env`, set the RTSP URLs with the camera credentials. Variables with `_LIVE_` are the go2rtc sources. The other URLs are used directly by Frigate for recording and detection. Percent-encode reserved characters in RTSP credentials.
- Place the YOLOv9-t ONNX export for 320 by 320 input at `frigate/config/model_cache/yolov9/yolov9-t-320.onnx`. See [Frigate's OpenVINO model setup](https://docs.frigate.video/configuration/object_detectors/#openvino-detector).
- Check the device mappings in `docker-compose.yaml` against your host. This deployment uses `/dev/dri/renderD128` for Intel acceleration and has additional USB, Coral and video device mappings.

```sh
docker compose config --quiet
docker compose up -d
```

The `eingang` camera uses its main stream for recording and detection. Frigate processes detection at 1920 by 1080 and 5 FPS. ArcFace is enabled for `eingang` only. Frigate downloads the face models as needed.

The two local environment files, ACME certificate state, recordings, model downloads, backups and Frigate's database are excluded from Git.

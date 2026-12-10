# Мониторинг devops-vm

Скопируйте три YAML-файла в ~/monitoring на учебной VM. Требуются rootful Docker, Compose V2 и образы с версиями из compose.yml.

```bash
cd ~/monitoring
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
```

С управляющего узла откройте туннель, указав фактический адрес VM.

```bash
ssh -i ~/.ssh/devops_vm -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:19090:127.0.0.1:9090 \
  -L 127.0.0.1:13000:127.0.0.1:3000 devops@192.168.56.101
```

Prometheus доступен на http://127.0.0.1:19090, Grafana на http://127.0.0.1:13000. При первом входе смените пароль администратора. Импортируйте dashboard.json с источником prometheus-lab.

После работы закройте туннель и выполните `sudo docker compose down` в ~/monitoring. Именованные тома сохранят данные. Привилегированный cAdvisor предназначен для выделенной учебной VM.

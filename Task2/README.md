# Task 2. Динамическое масштабирование приложения в Kubernetes

## Команды выполнения

Запуск локального кластера:

```bash
minikube start
```

Активация metrics-server:

```bash
minikube addons enable metrics-server
```

Применение манифестов:

```bash
kubectl apply -f Task2/deployment.yaml
kubectl apply -f Task2/service.yaml
kubectl apply -f Task2/hpa.yaml
```

Проверка созданных ресурсов:

```bash
kubectl get deployment scaletestapp
kubectl get service scaletestapp
kubectl get hpa scaletestapp
kubectl get pods -l app=scaletestapp
```

Получение URL приложения:

```bash
minikube service scaletestapp --url
```

Ручная проверка приложения:

```bash
curl <APP_URL>/
curl <APP_URL>/metrics
```

Ожидаемый результат:

- `GET /` возвращает идентификатор пода;
- `GET /metrics` возвращает метрики Prometheus, включая `http_requests_total`.

## Нагрузочное тестирование

Для генерации нагрузки подготовлен файл `locustfile.py`. Он описывает пользователя, который выполняет запрос `GET /` с паузой от 1 до 5 секунд.

Установка Locust, если он не установлен:

```bash
python3 -m pip install locust
```

Запуск Locust из директории `Task2`:

```bash
cd Task2
locust
```

После запуска нужно открыть веб-интерфейс:

```text
http://localhost:8089
```

В поле Host необходимо указать URL, полученный командой:

```bash
minikube service scaletestapp --url
```

Далее можно задать количество пользователей и скорость появления новых пользователей. Для проверки масштабирования следует постепенно повышать нагрузку и наблюдать за HPA.
Параметры 700 users и 70 ramp up дали умеренную нагрузку и система автоматически масштабировалась

## Проверка масштабирования

Команды наблюдения:

```bash
kubectl get hpa scaletestapp --watch
kubectl get pods -l app=scaletestapp --watch
```

Также можно открыть Kubernetes Dashboard:

```bash
minikube dashboard
```

Ожидаемое поведение:

1. При отсутствии нагрузки работает одна реплика приложения.
2. После роста нагрузки увеличивается потребление памяти.
3. HPA получает метрики через metrics-server.
4. Если средняя утилизация памяти превышает целевые `80%`, HPA увеличивает число реплик.
5. После снижения нагрузки количество реплик постепенно возвращается к минимальному значению.

Логи результата работы при возросшей нагрузке:
NAME           REFERENCE                 TARGETS           MINPODS   MAXPODS   REPLICAS   AGE
scaletestapp   Deployment/scaletestapp   memory: 11%/80%         1         10        1          35m
scaletestapp   Deployment/scaletestapp   memory: 97%/80%         1         10        1          38m
scaletestapp   Deployment/scaletestapp   memory: 85%/80%         1         10        2          39m
scaletestapp   Deployment/scaletestapp   memory: 41%/80%         1         10        2          41m
scaletestapp   Deployment/scaletestapp   memory: 36%/80%         1         10        2          52m
scaletestapp   Deployment/scaletestapp   memory: 67%/80%         1         10        1          52m

видим, что после того как память превысила порог, произошло масштабирование и появился второй под. После нагрузка на memory уменьшилась, и система вернула оставила 1 под, отключив второй
доп подтверждение в Task2/screenshots
# Практическое задание с самопроверкой «Базовые объекты K8S»
Вместо команды kubectl port-forward используем проброс портов сразу внутри манифестов и вешаем поды и сервисы на нестандартные порты, чтобы можно было запускать сразу несколько подов и сервисов и они не конфликтовали, а стандартные порты выхода в сеть (80, 443 и т. п.) не забивались. Использованы методы hostPort и NodePort.</br>
Создаём папку для манифестов:
```
tankist@ubuntu:~$ mkdir tankist-kubernetes-hw-2 && cd tankist-kubernetes-hw-2
```
Далее создаём манифест [hello-world-pod.yaml](project/hello-world-pod.yaml).</br>
```
tankist@ubuntu:~/tankist-kubernetes-hw-2$ nano hello-world-pod.yaml
```
Далее создаём манифест [netology-web-pod.yaml](project/netology-web-pod.yaml).</br>
```
tankist@ubuntu:~/tankist-kubernetes-hw-2$ nano netology-web-pod.yaml
```
Далее создаём манифест [netology-svc.yaml](project/netology-svc.yaml).</br>
```
tankist@ubuntu:~/tankist-kubernetes-hw-2$ nano netology-svc.yaml
```
После этого запускаем:
```
tankist@ubuntu:~/tankist-kubernetes-hw-2$ nano netology-svc.yaml
tankist@ubuntu:~/tankist-kubernetes-hw-2$ kubectl apply -f hello-world-pod.yaml
pod/hello-world created
tankist@ubuntu:~/tankist-kubernetes-hw-2$ kubectl apply -f netology-web-pod.yaml
pod/netology-web created
tankist@ubuntu:~/tankist-kubernetes-hw-2$ kubectl apply -f netology-svc.yaml
service/netology-svc created
```
Примерно через минуту поды и сервисы поднимутся.

<img src="img/%D0%97%D0%B0%D0%BF%D1%83%D1%89%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5%20%D0%BF%D0%BE%D0%B4%D1%8B.PNG" alt="Рисунок 1" width="auto" height="auto"></br>
Рисунок 1. Запущенные поды в дашборде.</br>
Демонстрация доступа к поду hello-world представлена на рисунке 2:

<img src="img/%D0%9F%D0%BE%D0%B4%20%D0%BF%D1%80%D0%B8%D0%B2%D0%B5%D1%82%20%D0%BC%D0%B8%D1%80.PNG" alt="Рисунок 2" width="auto" height="auto"></br>
Рисунок 2. Под hello-world.</br>
Демонстрация доступа к поду netology-web-pod представлена на рисунке 3:

<img src="img/%D0%9F%D0%BE%D0%B4%20%D0%BD%D0%B5%D1%82%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D1%8F%20%D0%B2%D0%B5%D0%B1.PNG" alt="Рисунок 3" width="auto" height="auto"></br>
Рисунок 3. Под netology-web-pod.</br>
Выводим список nodes и svc:
```
tankist@ubuntu:~/tankist-kubernetes-hw-2$ kubectl get pods,svc
NAME               READY   STATUS    RESTARTS   AGE
pod/hello-world    1/1     Running   0          20m
pod/netology-web   1/1     Running   0          20m
NAME                   TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)           AGE
service/kubernetes     ClusterIP   10.152.183.1     <none>        443/TCP           48d
service/netology-svc   NodePort    10.152.183.223   <none>        18082:31082/TCP   46m
```

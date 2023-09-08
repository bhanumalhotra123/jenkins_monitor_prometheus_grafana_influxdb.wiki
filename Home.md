Prometheus is a time series database and is designed to monitor targets.

Servers, databases, standalone virtual machines, pretty much everything can be monitored with Prometheus.

When does it fit?

Purely numeric time series
It fits both machine-centric monitoring and highly dynamic service-oriented architectures
It is designed for reliability during a system outage, it allows you to quickly diagnose problems.

What does it not fit?

If you need 100% accuracy, such as for per-request billing Prometheus is not a good choice.



**architecture**

![image](https://github.com/bhanumalhotra123/jenkins_monitor_prometheus_grafana_influxdb/assets/144083659/5dc3a0b5-823f-4447-b9f7-17710dc4b97a)

Pull metrics ---> Store --> Push artifacts


Prometheus scrap the data from the target, it stores in prometheus service as time series data.
then you can apply your rules for custom metrics ----> Send Alerts or Create dashboards to visualise using tools like grafana.





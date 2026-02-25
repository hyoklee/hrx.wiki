# 0

Open S3 service port and test:

# +
```
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 4566 -j DNAT  --to-destination 127.0.0.1:4566
sudo iptables -t nat -L PREROUTING -n --line-numbers
ssh -o ConnectTimeout=5 giraffe "curl -s  http://10.10.10.220:4566/_localstack/health" 2>&1
```

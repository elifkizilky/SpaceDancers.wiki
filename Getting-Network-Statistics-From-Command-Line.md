I used below commands and then i got the network statistics. Here are the image:
![image](https://github.com/elifkizilky/SpaceDancers/assets/69367633/617d296b-6b36-40a3-8bf4-abb0027e291b)


When i gave the -x option to the mn command, it opened me terminal emulators for the switch and hosts. Then i made the h1 server, h4 client; with the command `iperf -c 10.1.1.4 -P 10`, it created 10 parallel threads to send packet to the server. Afterwards, i got the flow statistics from the command `sudo ovs-ofctl -O OpenFlow13 dump-flows s1`

Mininet Topology

```
sudo mn --controller=remote,ip=127.0.0.1 --mac -i 10.1.1.0/24 --switch=ovsk,protocols=OpenFlow13 --topo=single,4   -x
```

Check the flows

```
sudo ovs-ofctl -O OpenFlow13 dump-flows s1
```

Lets Ping and watch the flows


Perform IPERF Test

h4 node
```
iperf -s
```
h1 node
```
iperf -c 10.1.1.4 -P 10
```


OVS flows
```
sudo ovs-ofctl -O OpenFlow13 dump-flows s1
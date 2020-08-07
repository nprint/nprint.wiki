nPrint transforms each packet encountered into its specially-crafted binary representation. We have built nPrint to mirror the ussage of many classic traffic-sniffing tools. For example:

    $ nprint

Will hook on to the default interface, sniff packets, and print out nPrints for each packet seen which we have implemented. If you see something like:

    $ Couldn't open device: eno1: You don't have permission to capture on that device (socket: Operation not permitted)

After running nPrint, you need to either run with `sudo` or choose an interface which you have permissions to capture from. You can specify an interface with the `-d` option. Let's also choose a number of packets to capture before exiting with `-c`

    $ nprint -d eno1 -c 10

The output will be something like: 

    ip
    1.2.3.4,
    2.3.4.5,
    1.2.3.4,
    3.4.5.6,
    fe80::47ff:1111:2222:aaaa,
    2.3.4.5,

The first line is a header line which correlates each bit to its value in a header. The first column of nPrints is **always** the source IP address of the packet, no matter if it is IPv4 or IPv6. This is used as a "key" column for the csv. By default, nPrint doesn''t print anything other than the ip address of the packet sniffed. This is to reduce the size of the nPrints. Any protocol (that is implemented) that you want to include in the nPrint, you just flag. For example:

    $ nprint -d eno1 -c 10 -u

Will capture the first 10 packets seen and print UDP nPrints. Note that this does not **filter** for udp traffic, but simply prints the UDP nPrint of each packet seen, regardless of the actual packet type. Example output:

```
ip,udp_sport_0,udp_sport_1,udp_sport_2,udp_sport_3,udp_sport_4,udp_sport_5,udp_sport_6,udp_sport_7,udp_sport_8,udp_sport_9,udp_sport_10,udp_sport_11,udp_sport_12,udp_sport_13,udp_sport_14,udp_sport_15,udp_dport_0,udp_dport_1,udp_dport_2,udp_dport_3,udp_dport_4,udp_dport_5,udp_dport_6,udp_dport_7,udp_dport_8,udp_dport_9,udp_dport_10,udp_dport_11,udp_dport_12,udp_dport_13,udp_dport_14,udp_dport_15,udp_len_0,udp_len_1,udp_len_2,udp_len_3,udp_len_4,udp_len_5,udp_len_6,udp_len_7,udp_len_8,udp_len_9,udp_len_10,udp_len_11,udp_len_12,udp_len_13,udp_len_14,udp_len_15,udp_cksum_0,udp_cksum_1,udp_cksum_2,udp_cksum_3,udp_cksum_4,udp_cksum_5,udp_cksum_6,udp_cksum_7,udp_cksum_8,udp_cksum_9,udp_cksum_10,udp_cksum_11,udp_cksum_12,udp_cksum_13,udp_cksum_14,udp_cksum_15
1.2.3.4,1,1,0,1,0,1,1,0,1,0,0,0,0,0,1,1,1,1,0,1,0,1,1,0,1,0,0,0,0,0,1,1,0,0,0,0,0,0,0,1,0,0,0,0,1,1,1,1,1,0,0,1,0,0,1,1,0,0,1,0,1,0,1,0
1.2.3.4,1,1,1,0,1,0,1,0,0,1,1,0,0,1,1,1,0,0,0,0,0,1,1,1,1,1,0,1,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,1,0,1,1,1,0,0,0,1,0,0,0,1,0,1,0,0,0,0,0
4.3.2.1,1,1,1,0,1,0,1,0,0,1,1,0,0,1,1,1,0,0,0,0,0,1,1,1,1,1,0,1,0,1,1,1,0,0,0,0,0,0,0,0,0,0,0,1,1,0,1,1,1,0,0,0,1,0,0,0,1,0,1,0,0,0,0,1 1.2.3.4,1,1,0,1,1,1,1,0,0,1,0,1,0,1,1,1,0,0,0,0,0,1,1,1,1,1,0,1,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,1,0,1,1,1,0,0,1,0,1,0,0,1,0,1,1,0,0,0,0
4.3.2.1,1,1,0,1,1,1,1,0,0,1,0,1,0,1,1,1,0,0,0,0,0,1,1,1,1,1,0,1,0,1,1,1,0,0,0,0,0,0,0,0,0,0,0,1,1,0,1,1,1,0,0,1,0,1,0,0,1,0,1,1,0,0,0,1
4.3.2.1,1,1,0,1,0,1,1,0,1,0,0,0,0,0,1,1,1,1,0,1,0,1,1,0,1,0,0,0,0,0,1,1,0,0,0,0,0,0,0,1,0,0,0,0,1,1,1,1,0,1,1,0,1,1,1,0,0,0,1,0,1,1,0,1
5.6.7.8,1,1,0,1,0,1,1,0,1,0,0,0,0,0,1,1,1,1,0,1,0,1,1,0,1,0,0,0,0,0,1,1,0,0,0,0,0,0,0,1,0,0,0,0,1,1,1,1,0,0,0,1,1,0,0,0,0,1,0,1,0,1,0,0
7.8.9.1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
7.8.9.1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
1.2.3.4,1,1,0,1,0,0,1,1,1,0,1,1,1,1,1,1,0,0,0,0,0,1,1,1,1,1,0,1,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,1,0,1,1,1,0,0,1,1,1,1,1,0,1,0,0,1,0,0,0
```

We see that both packets from 7.8.9.1 consist of all -1 bits. This is because the two packets from this address were actually **ICMP** packets, and we fill in the bits of the UDP nPrint (which don't actually exist) with -1 values.

Running other protocols is just as simple, just set the flags of the nPrints you want to generate. A few examples:

    $ nprint -u -4 -t

Creates IPv4 | TCP | UDP nPrints.

    $ nprint -4 -6 -t -u -i

Creates IPv4 | IPv6 | TCP | UDP | ICMP nPrints. We can also specify a specific number of payload bytes to capture in the nPrint with `-p`.

    $ nprint -4 -t -p 20

Will capture IPv4 | TCP | 20 First Payload Byte nPrints from live traffic. **Any** combination of flags will work, and create the corresponding nPrints.

    $ nprint --help 

Prints all of the implemented protocols.
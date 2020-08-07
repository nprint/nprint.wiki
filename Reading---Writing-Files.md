nPrint output is always a well formatted CSV, where the first column is **always** the source IP for the packet in the line. The columns (features / bits) in each line vary depending on the flags given to the program. By default, nPrint output is directed to `stdout`. nPrints are pretty redundant (repeating 0s, 1s, and -1s), so they can be compressed to save **a ton** of space. We even easily even compress them live through a pipe.

    $ nprint -p 1 | gzip -c > compressed-nprint.npt.gz

If you want to write directly to file just use `-w`.

    $ nprint -p 1 -w 1-byte-payload.npt

Instead of capturing live, nPrint can digest 3 types of files:

Typical `pcap` format.

    $ nprint -r test.pcap

Hex encoded `csv` format (output of some Zmap scans)

    $ nprint -r packets.cs

Finally, nPrint can take a previously generated nPrint and _recreate_ a `pcap` of the traffic with the `-z` (reverse) option. This is incredibly useful to test nPrint on new protocols, as we can create a `pcap`, run nPrint to create nPrints of the traffic, then run the nPrint back through the system to recreate the original traffic as a `pcap` and test the entire system. **Special Note** timestamps and Ethernet headers are currently not rebuilt through this method.

    $ nprint -r old-nprint.npt -w rebuilt-traffic.pcap


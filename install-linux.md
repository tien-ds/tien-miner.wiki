# install depass-miner
## 1.Download source code
```
git clone https://github.com/tien-ds/tien-miner
```
## 2.Compile
```
go build -x -tags main github.com/ds/depaas/cmd/miner
```
## 3.Run
```
./miner
```
### Run with daemon
```
nohup ./miner > miner.log &
```
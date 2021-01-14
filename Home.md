# Welcome to the KC705_TIPS wiki!
This page is currently only available in Japanese.

- レジスタマップ(UDP)  
([yfujii02/TDCKC705/extinction.srcs/sources_1/new/LOC_REG.v](https://github.com/yfujii02/TDCKC705/blob/master/extinction.srcs/sources_1/new/LOC_REG.v)を参照)  

| 番地 | サイズ | デフォルト値 | 意味 |
:---:|:---:|:---:|:---:
| 0x00 | 1 byte | 0x00 | 下位3 bitがTrigger Mode(0b000: TDC, 0b001: MCS, etc) |
| 0x01 | 1 byte | 0x00 | データ転送(0x00: Stop, 0x01: Start) |
| 0x02 | 1 byte | 0x00 | 0x01: Reset(Resetしたら0x00に戻すこと) |
| 0x03 | 1 byte | 0x07 | 下位4 bitがBOARD_ID(SW11の1-3の0と1に対応) |
| 0x04 | 1 byte | 0x00 | NC |
| 0x05 | 1 byte | 0x00 | NC |
| 0x06 | 1 byte | 0x00 | 16 bitのSpill Countのうち上位8 bit |
| 0x07 | 1 byte | 0x00 | 16 bitのSpill Countのうち下位8 bit |
| 0x08 | 1 byte | 0x01 | Header |
| 0x09 | 1 byte | 0x23 | Header |
| 0x0A | 1 byte | 0x45 | Header |
| 0x0B | 1 byte | 0x67 | Header |
| 0x0C | 1 byte | 0xAA | Footer |
| 0x0D | 1 byte | 0xAA | Footer |
| 0x0E | 1 byte | 0xAA | Footer |
| 0x0F | 1 byte | 0xAA | Footer |  

- レジスタの読み書き(UDP)  
RBCPを利用
  - 読み込み  
`data = rbcp.read(読み込むレジスタの番地,読み込むデータのサイズ(byte単位))`  
例.) 番地`0x0C`にあるFooterの値(`1 byte`)を読み込む場合  
`data = rbcp.read(0x0C,1)`  
  - 書き込み  
`rbcp.write(書き込むレジスタの番地,"書き込む値")`  
例.) 番地`0x0C`にあるFooterの値(1 byte)を`0xAB`に書き換える場合  
`rbcp.write(0x0C,str(0xAB))`

- **ファームウェアの動作について(個人的なメモ)**  
  - **信号の立ち上がり(立ち下がり)を知る**  
2 bit分の立ち上がり判定用Edgeレジスタを用意する  
クロックの立ち上がりごとに、現在の下位1 bitを上位1 bitにシフトし、信号があればEdgeレジスタの下位1 bitに1を入れる  
もしもあるクロックの立ち上がりにEdgeレジスタが01ならば、ひとつ前のクロックの立ち上がりには信号が来ておらず、そこから現在のクロックの立ち上がりまでに信号が初めて来たことが保証される  
(逆に、立ち下がりについては、Edgeレジスタが10かを見れば良い)  

  - **レジスタについて**  
(ほぼ全ての？)レジスタは同期リセット  

  - **タイミングチャート**  
![timing-chart](https://user-images.githubusercontent.com/71382123/104121894-0edc3380-5385-11eb-83c5-4fd0641d3d94.png) 

- **その他(個人的なメモ)**  
  - **np.append()は遅い**  
おそらく、numpyはCで書かれているので、動的な配列の確保に手間取って、np.append()される度に新たにメモリーを確保している。とにかく、np.append()は遅い。（どうしてもfor文と組み合わせるなら、listで処理してから、最後にndarrayに変えた方がましなはず(追記. listのappend()もnp.append()と対して差はなかった、むしろ気持ち遅いくらい)）
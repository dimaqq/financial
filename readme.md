
### Currency conversion quotes

* Download https://www.mizuhobank.co.jp/market/quote.csv

### Get data


### Fix up the data

* SRS Mapletree Industrial special rights issue (subscribed) not recorded, add it back
* Tesla split is not recorded, add it back

```diff
--- /Users/dima/Downloads/TransactionHistory_16-06-2026 (1).csv	2026-06-16 20:16:02
+++ /Users/dima/Downloads/TransactionHistory_17-06-2026.csv	2026-06-17 13:01:40
@@ -1,4 +1,4 @@
-Generated on 16-06-2026 07:16 SGT
+Generated on 17-06-2026 07:58 SGT
 Date,Account,Code,Name,Action,Quantity,Price,Nett amount,Contract/Reference,
 "11/06/2026","Cash","EOG","EOG RESOURCES","Sell","2,400","140.52250","336,143.60","3540923901","","",
 ,0681325,NYS,Stock,,,USD,USD,,
@@ -128,12 +128,18 @@
 ,0681325,NMS,Stock,,,USD,USD,,
 "26/10/2021","Cash","TSLA","TESLA INC","Sell","100","1,030.50000","102,718.68","1698237801","","",
 ,0681325,NMS,Stock,,,USD,USD,,
+"11/06/2021","SRS","ME8U","MAPLETREE IND TR","Buy","795","2.64000","2098.8","2784910001","","",
+,0681325,SGX,Stock,,,SGD,SGD,,# Special rights issue, manually entered... CDP or SRS?
 "04/06/2021","Cash","TSLA","TESLA INC","Buy","15","578.98900","8,712.71","1561823401","","",
 ,0681325,NMS,Stock,,,USD,USD,,
 "06/11/2020","SRS","N2IU","MAPLETREE PANASIA COM TR","Buy","2,200","1.91000","4,230.93","1325996601","","",
 ,0681325,SGX,Stock,,,SGD,SGD,,
 "05/11/2020","CDP","N2IU","MAPLETREE PANASIA COM TR","Buy","9,000","1.89000","17,067.71","1324979901","","",
 ,0681325,SGX,Stock,,,SGD,SGD,,
+"31/08/2020","Cash","TSLA","TESLA INC","Stock Split (Credit)","fix","","","65354","","",
+,0681325,NMS,Stock,,,,,,
+"31/08/2020","Cash","TSLA","TESLA INC","Stock Split (Debit) 5:1","fix","","","65354","","",
+,0681325,NMS,Stock,,,,,,
 "23/04/2019","SRS","ME8U","MAPLETREE IND TR","Buy","1,100","2.08000","2,316.11","7845359001","","",
 ,0681325,SGX,Stock,,,SGD,SGD,,
 "22/04/2019","Cash","TSLA","TESLA INC","Buy","40","269.00000","14,673.02","7841166001","","",
```


### Use it

* `python main.py ~/Downloads/TransactionHistory_17-06-2026.csv MU`



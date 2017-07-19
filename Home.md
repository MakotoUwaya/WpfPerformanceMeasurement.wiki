Welcome to the WpfPerformanceMeasurement wiki!

バックグラウンドでUI要素を生成するとメモリリークが発生する挙動について、
シュミレーションを行っています。
http://grabacr.net/archives/1851

スレッド毎にDispatcherをシャットダウンすれば、リークは発生しません。

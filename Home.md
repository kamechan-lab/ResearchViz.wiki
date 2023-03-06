**概要**  
測定データのグラフ化を即時に行え、かつ綺麗なグラフを作製するプログラムです。  
x軸、y軸の範囲や主目盛り、補助目盛等も全てキーボード操作で即座に変更できます。  
・**ファイル・ディレクトリを指定するだけ**で含まれているcsv, tabファイルをグラフ化します。  
・凡例や説明書きを**非常に自由度高く**グラフ内に書き込めます。  

特に所属研究グループの測定データの処理でよく使う以下に対応しています。  
・規格化を自動で行えます。  
・光学計算によく使う曲線の面積を自動で算出できます。  

個々の研究で様々な処理方法があると思いますが、このプログラムはGrapherクラスに描画機能が集約されているため、ResearchVizLib/calcにあるように個々の処理をpythonで記述して当クラスと連結させることで**一瞬で所望の処理をしたグラフを取得**できます。

以下の画像が得られるグラフの例になります。  

<img src="https://user-images.githubusercontent.com/127114095/223242973-3f8c87c3-c00d-4121-8376-5d37a7622518.png" width="440px">


<img src="https://user-images.githubusercontent.com/127114095/223243625-cbec08d9-e96c-44f3-bb05-933628305334.png" width="440px">


<img src="https://user-images.githubusercontent.com/127114095/223243856-7a7ee764-aab9-46f6-832f-765c59ff7f37.png" width="440px">


<img src="https://user-images.githubusercontent.com/127114095/223244372-2a3db56e-5911-4e4e-b445-5c7cfc60e185.png" width="440px">


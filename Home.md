Welcome to the 2016fallcp_hw wiki!

#W1

##機械設計主題教學

創造力三元素, 機械設計的六種表達, 協同設計的四大面向.

強化創造能力 - 自學力、程式力與想像力 (Creative Competencies)

熟習六種表達 - 口語、文字、2D、3D、理論與實體表達 (Six Presentation Methods)

融入協同設計 - 電腦、網路、軟硬體工具與協同專案 (Collaborative Designs)

設定proxy

proxy.mde.tw

3128

#W2

https://40023247.github.io/2016fallcp_hw/

https://40023247.github.io/2016fallcp_hw/blog/

#W3

path影音存檔目錄 (位置)

recording options (影音設備選定)

shift+Print Scr (開始錄製/停止錄製)

Zoomlt內建工具 (縮放螢幕、書寫版面)

C:\mde\ana2016fal\data\apps

ShareX錄製視頻

Vimeo上傳視頻 (虎尾科大機械設計工程)

#W4

https://github.com/40023247/2016fallcp_hw.git

https://github.com/mdecourse/2016fallcpb.git

git config --global user.name "40023247"

git config --global user.email 40023247@gm.nfu.edu.tw

git clone

git add -A

git commit -m "message"

git push origin gh-pages

#W6

leo程式

CTRL+U可向上移動

CTRL+D可向下移動

CTRL+L向左

CTRL+R向右

CTRL+B可執行

CTRL+I增加子節點

網製.md pelican-blog右鍵goto script

找到近端 選取pelican-blog

#W10

leo editor

以程式方法管理資料

有從屬關係架構

網誌

Web blog = Weblog (WWW -> browser)
  
  category

  tag

  search

  date

pelican markdown html

for i in range(5):

print("hello")

except:

g.es("hello")

pelican 將 markdown 格式內容轉為有架構的 html

下禮拜上課之前, 請每人到圖書館至少借一本與本課程有關連的書, 並利用三個禮拜閱讀完畢, 將心得寫在個人的網誌上

#W11

登入 https://pygroup-ag100.rhcloud.com

課程名稱填入:2016fallcp-w11

請每位學員就 w10 的進度內容練習自我評分

評分說明:

輸入練習的影片與練習網誌連結

w10 課程心得

#W12 進度

1.各學員完成吉他和絃圖繪圖, 並將程式利用 def 函式定義完成.

2.各學員在個人網誌整理圖書閱讀心得.

3.各組將 http://mde.tw/2016fallcp/course/Python3Programs.txt 中的程式, 分門別類 (def 在第六節) , 利用 Brython 執行範例, 並在各

程式加上說明, 以 pre 標註放到個人網誌中.

W12 進度

Windows 7 64 位元環境專用的可攜 Python3.4 解譯環境與 Leo Editor 5.4 版編輯器下載: 

http://service.mde.tw/downloads/Ana3__win7_64_201612.7z

在純 IPV6 環境下, 以 IP 設定 proxy, /home/.gitconfig 檔案內容:

[http]

proxy = [2001:288:6004:17::17]:3128

[https]

proxy = [2001:288:6004:17::17]:3128

[user]

name = your_github_login_name

email = your_github@login_email

#W13

請各組在 W14 上課之前, 在各組員的課程網誌中, 利用 http://mde.tw/2016fallcp/blog/w11-brython-hui-tu-fan-li.html 的各把位音名列印

範例, 列出一把吉他 19 個把位各弦的音名代號.

當版本上傳後 github pages 無法正確更新, 試著 git rm -f -r plugin/liquid_tags/test_data 後提交推送.

#W14

https://github.com/fuchssarahe/guiter_practice

#W15

W15-W17 整理各週教學影片重點, 將內容與練習程式及影片放到個人作業網誌

W18 每位學員根據教學內容,製作一個專題, 並在期末考後一週的星期三 24:00 之前, 將專題報告放到個人網誌

cpa_w14-1 教學影片重點:

leo 檔案 settings 節點用法

ctrl + u (upper) 功效? 還有那些相關快捷鍵?

如何讓 settings 節點生效?

@path 節點指令用法

@edit 節點指令用法

何謂 markdown 檔案, 與 html 關係?

如何導入 Brython?

如何啟動 Brython?

如何編寫 Brython 程式?

@button 節點指令用法

pelican 是甚麼? 與 Markdown 檔案關係?

為何需要 @button https_server?

啟動 https_server 為何需要 localhost.crt 與 localhost.key?

pelican 的 plugin 有何功能?

至今我們用了那些 pelican 的 plugin?

pelican 轉檔如何偵錯?

如何複製或者搬動 leo 的節點?

何謂網誌? Weblog?

input() 的用法, alert() 的用法

def 函式用法

document["id_name"] 如何使用

document[].bind() 如何讓滑鼠 click 執行 brython 函式?

<= 在 Brython 程式中的用法

#W18

期末考週個人自評驗證題目

1. 請在個人的2016fallcp_hw 網頁中,新增日期為 2017-01-09的網誌文章,標題請使用"2016fallcp 期末考週",內容請寫:

W17 心得與程式範例:



W18 心得與程式範例:



W19 心得與程式範例:

其中各州心得鑲入個人現場操作vimeo影片 (必須是 2017-01-09 13:20之後上傳)

以pre附上練習的範例執行,以及課程影片的摘要
## 操作步驟：

# 第一，下載並安裝 MSYS2
到 [ MSYS2 網站][ref-1]下載  MSYS2 (建議下載 x86 的那個)
安裝之後點開，在電腦位置的地方選擇 ```C:\msys64```，然後一路按 ```next``` 

# 第二，在 MSYS2 安裝 MinGW 編譯器
![MSYS 終端機](image/MSYS.png "安裝完跳出的視窗")
安裝完應該會跳出這個視窗，在視窗中輸入
```bash
pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
```
系統會詢問要安裝哪些套件，直接按 Enter（代表全部安裝）
接著出現 Proceed with installation? [Y/n]，輸入 Y 後按 Enter，等待下載與安裝跑完（約 1～3 分鐘）。

# 第三，將路徑加入 Windows 環境變數
1. 按下鍵盤的 Win 鍵，搜尋並點擊 「編輯系統環境變數」。
2. 點擊右下角的 「環境變數(N)...」。
3. 在上方「使用者變數」或下方「系統變數」區塊中找到 Path，選取後點擊 「編輯(E)...」。
4. 點擊右側 「新增(N)」，貼上你的編譯器路徑：
```text
C:\msys64\ucrt64\bin
```
一路按 「確定」 關閉所有視窗（若原本已開啟 VS Code，請完全關閉後重新開啟）。

# 第四，在 VS Code 安裝必要擴充套件
1. 開啟 VS Code，點擊左側欄位的 「延伸模組 (Extensions)」 圖示（或按快捷鍵 Ctrl + Shift + X）。
2. 搜尋 C/C++，找到 Microsoft 官方推出的 C/C++ 套件並點擊 Install。
3. （選用，適合單檔快速執行）搜尋 Code Runner 並點擊 Install。

接下來，你只要在 VScode 中新增一個 CPP 檔案，按下 Run，就能執行了<br>
這邊提供給大家的測試程式：
```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello VS Code & MinGW!" << endl;
    return 0;
}
```

補充提醒，如果大家想要在終端機寫程式，可以用以下程式確認有沒有安裝 C++
```bash
g++ --version
或是
g++ --v
```

[ref-1]:https://www.msys2.org/ " MSYS2 下載網站"
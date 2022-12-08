# WhatToWeEat

## 專案建置懶人包
目前還沒有docker

把專案clone下來後，有分成frontend和backend的資料夾，記得先進入對應資料夾再操作

### 前端
請先準備好Ｎode 16環境
如要開發前端，建議連後端一起建置才有api

1. `npm install` 安裝所有套件
2. 建置前端假api (後端還沒做好時，先用這個測試用)
```
npm i -g json-server
json-server -p 4000 data.json
```

3. `npm run dev` 跑起來

### 後端
請先準備好Python3環境
1. `pip install poetry`，安裝套件管理的套件
2. `poetry install` 安裝所有套件
3. `poetry run flask run` 跑起來

目前在專案建置還有很大的優化空間，歡迎更動。


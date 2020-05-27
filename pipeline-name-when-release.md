pipeline 如果單純只是更新的話，名字請保持一樣，使用 git 做版本管理  
非必要不要加上後綴如 v2, debug 等，會減少 marvin 那邊 bulid package 的時候還要手動改名字的工  
如果每次 release 內容有出現先前沒有的新 pipeline config （不同 name）需要讓 marvin 知道，因為要手動多包 config 進去
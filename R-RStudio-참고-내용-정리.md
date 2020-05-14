update: 20.05.14
update: 19.12.11
update: 19.09.24

### A-1. enviroment clean: 환경데이터 제거하기
+ rm(list=ls())

### A-2. Consol clean: 콘솔창 내용 지우기
+ Ctril + L

### A-3. Plots clean: Plot  제거하기
+ dev.off()

+ remove.packages(c("ggplot2", "data.table"))
+ install.packages('ggplot2', dep = TRUE)
+ install.packages('data.table', dep = TRUE)

### A-4. source loading
+ source("mini-PJ_01.R", encoding="utf-8")

### B. R Studio 옵션 설정하기 (Global Options)
#### B-1. 한글 주석 깨짐 방지 설정하기 (인코딩) 
 Tools > Global Option > Code > Saving > Default text encoding ==> utf-8

#### B-2. Change Font Size
 Tools > Global Option > Appearance > Editor font size

### C. R Studio 단축키
+ 주석 설정/해제: Ctrl + Shift + C , Cmd + Shift + C (mac)
+ Run : Ctrl + Enter 
+ Windows 이동: script Win(Ctrl + 1), console Win(Ctrl + 2) 

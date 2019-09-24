# R/RStudio 참고 내용 정리
update: 19.09.24

## enviroment clean: 환경데이터 제거하기
rm(list=ls())

## Consol clean: 콘솔창 내용 지우기
Ctril + L

## Plots clean: Plot  제거하기
dev.off()

remove.packages(c("ggplot2", "data.table"))
install.packages('ggplot2', dep = TRUE)
install.packages('data.table', dep = TRUE)

## source loding
source("mini-PJ_01.R", encoding="utf-8")

## =========================================
## R Studio 옵션 설정하기 (Global Options)
  출처: https://kkokkilkon.tistory.com/8 [꼬낄콘의 분석일지]

## 한글 주석 깨짐 방지 설정하기 (인코딩) 
 Tools > Global Option > Code > Saving > Default text encoding ==> utf-8

## Change Font Size
 Tools > Global Option > Appearance > Editor font size
# 
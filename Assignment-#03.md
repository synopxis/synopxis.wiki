![1](https://user-images.githubusercontent.com/113003561/191166160-0acf7271-c530-4ce8-9617-6a0299e29835.JPG)

필요 함수 packages 다운로드

![2](https://user-images.githubusercontent.com/113003561/191166214-8117820e-62bb-4bee-a266-28227ab1a4a7.JPG)

shape에 shp 파일 불러오기

![3](https://user-images.githubusercontent.com/113003561/191166229-cb45676c-bee1-43d1-a163-3eaa5fb6896d.JPG)

plot 과 summary 사용

![4](https://user-images.githubusercontent.com/113003561/191166253-db3bfd41-cc7d-46ba-b6a6-1ab2df87540d.JPG)

mycsv로 fly-tipping-borough.csv파일 불러오기

![5](https://user-images.githubusercontent.com/113003561/191166302-e912e806-2e6d-4f54-abbf-e36f09568190.JPG)

1) merge 명령어로 shp파일과 csv파일 결합
2) tmap 함수 package 사용 후 결과 확인


***
사용 명령어

***
install.packages(c("RColorBrewer", "sp", "rgeos", 
                   "tmaptools", "sf", "downloader", "rgdal", 
                   "geojsonio","classInt", "tmap","maptools"))

library(sf)

shape = st_read("C:/Users/USER/Desktop/R/wk2/statistical-gis-boundaries-london/statistical-gis-boundaries-london/ESRI")

plot(shape)

summary(shape)

library(tmap)

mycsv = read.csv("C:/Users/USER/Desktop/R/wk2/fly-tipping-borough .csv",fileEncoding = "euc-kr", skip = 1)

mycsv

shape = shape%>%
  merge(.,
        mycsv,
        by.x="GSS_CODE",
        by.y="행레이블")

shape%>%
  head(., n=10)

tmap_mode("plot")

shape%>%
  qtm(., fill = "총합계")

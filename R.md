# R: How to make professional and beautiful plots

-- Yang Eric Li

### 1. lnstall R and Rstudio

**R: **[https://www.r-project.org/](https://www.r-project.org/)

![](/assets/import.png)

**RStudio:** [https://www.rstudio.com/](https://www.rstudio.com/)

![](https://www.rstudio.com/wp-content/uploads/2016/09/RStudio-Logo-Blue-Gray-125.png)

Open RStudio platform:

![](/assets/Rstudio.png)

### 2. R basics

**R reference card:**

[https://cran.r-project.org/doc/contrib/Short-refcard.pdf](https://cran.r-project.org/doc/contrib/Short-refcard.pdf)![](/assets/R reference card.png)

* **basic data types**

```
> x = 10.5 # assign a decimal value
> x # print the value of x
[1] 10.5
> class(x) # print the class name of x
[1] "numeric"

> y = as.integer(3)
> y # print the value of y
[1] 3
> class(y) # print the class name of y
[1] "integer"

> z = 1 + 2i # create a complex number
> z # print the value of z
[1] 1+2i
> class(z) # print the class name of z
[1] "complex"

> x = 1; y = 2 # sample values
> z = x > y # is x larger than y?
> z # print the logical value
[1] FALSE
> class(z) # print the class name of z
[1] "logical"

> x = as.character(10.5)
> x # print the character string
[1] "10.5"
> class(x) # print the class name of x
[1] "character"
```

* **vector**

```
> c(2, 3, 5)
[1] 2 3 5

> n = c(2, 3, 5)
> s = c("aa", "bb", "cc", "dd", "ee")
> c(n, s)
[1] "2" "3" "5" "aa" "bb" "cc" "dd" "ee"

> s = c("aa", "bb", "cc", "dd", "ee")
> s[3]
[1] "cc"
```

* **matrix**

```
> B = matrix(
+ c(2, 4, 3, 1, 5, 7),
+ nrow=3,
+ ncol=2)

> B # B has 3 rows and 2 columns
[,1] [,2]
[1,] 2 1
[2,] 4 5
[3,] 3 7
```

* **list**

```
> n = c(2, 3, 5)
> s = c("aa", "bb", "cc", "dd", "ee")
> b = c(TRUE, FALSE, TRUE, FALSE, FALSE)
> x = list(n, s, b, 3) # x contains copies of n, s, b
```

* **data frame**

```
> n = c(2, 3, 5)
> s = c("aa", "bb", "cc")
> b = c(TRUE, FALSE, TRUE)
> df = data.frame(n, s, b) # df is a data frame
> df
n s b
1 2 aa TRUE
2 3 bb FALSE
3 5 cc TRUE
```

###

### 3. install.packages

```
> install.packages("PACKAGE")

# using bioconductor.org
> source("https://bioconductor.org/biocLite.R")
> biocLite("PACKAGE")
```

**Common used packages**

* To load data:

> * **RMySQL:** read in data from a database or Excel.
> * **xlsx:** read in data from a Excel.

* To manipulate data:

> * **stringr:** easy to learn tools for regular expressions and character strings.
> * **reshape2:** transform data between wide and long formats.

* To visualize data:

> * **gplots:** heatmap.2
> * **ggplot2:** plotting system for R, based on the grammar of graphics
> * **plotly:** R package for creating interactive web-based graphs

* To model data:

> * **lme4, nlme:** Linear and Non-linear mixed effects models
> * **randomForest: **Random forest methods from machine learning
> * **glmnet:** Lasso and elastic-net regression methods with cross validation
> * **NMF:** do non-negative matrix factorization

* To do bioinformatics:

> * **limma, DESeq2, edgeR:** do differential expression \([https://www.nature.com/articles/nprot.2013.099\](https://www.nature.com/articles/nprot.2013.099%29\)
> * **survival:** Tools for survival analysis
> * **motifRG, MotIV, MotifDb:** motif search and enrichment
> * **enrichR:** GO term enrichment

* To write your own R packages:

> * devtools: An essential suite of tools for turning your code into an R package.

### 4. Statistics

**R reference card \(introductory statistics\):**

[http://www.u.arizona.edu/~kuchi/Courses/MAT167/Files/R-refcard.pdf](http://www.u.arizona.edu/~kuchi/Courses/MAT167/Files/R-refcard.pdf)![](/assets/R statistics.png)

### 5. Data mining

**R reference card \(data mining\):**

[https://cran.r-project.org/doc/contrib/YanchangZhao-refcard-data-mining.pdf](https://cran.r-project.org/doc/contrib/YanchangZhao-refcard-data-mining.pdf "R Reference Card for Data Mining")![](/assets/R data mining.png)

### 6. Data visualizations

**Basic visualizations**

* Histogram

```
> library(RColorBrewer)
> data(VADeaths)
> head(VADeaths[,1:4])
Rural Male Rural Female Urban Male Urban Female
50-54 11.7 8.7 15.4 8.4
55-59 18.1 11.7 24.3 13.6
60-64 26.9 20.3 37.0 19.3
65-69 41.0 30.9 54.6 35.1
70-74 66.0 54.3 71.1 50.0

> par(mfrow=c(2,3))
> hist(VADeaths,breaks=10, col=brewer.pal(3,"Set3"),main="Set3 3 colors")
> hist(VADeaths,breaks=3 ,col=brewer.pal(3,"Set2"),main="Set2 3 colors")
> hist(VADeaths,breaks=7, col=brewer.pal(3,"Set1"),main="Set1 3 colors")
> hist(VADeaths,,breaks= 2, col=brewer.pal(8,"Set3"),main="Set3 8 colors")
> hist(VADeaths,col=brewer.pal(8,"Greys"),main="Greys 8 colors")
> hist(VADeaths,col=brewer.pal(8,"Greens"),main="Greens 8 colors")
```

![](/assets/histogram.png)

* Bar / Line Chart

```
> AirPassengers
Jan Feb Mar Apr May Jun Jul Aug Sep Oct Nov Dec
1949 112 118 132 129 121 135 148 148 136 119 104 118
1950 115 126 141 135 125 149 170 170 158 133 114 140
1951 145 150 178 163 172 178 199 199 184 162 146 166
1952 171 180 193 181 183 218 230 242 209 191 172 194
1953 196 196 236 235 229 243 264 272 237 211 180 201
1954 204 188 235 227 234 264 302 293 259 229 203 229
1955 242 233 267 269 270 315 364 347 312 274 237 278
1956 284 277 317 313 318 374 413 405 355 306 271 306
1957 315 301 356 348 355 422 465 467 404 347 305 336
1958 340 318 362 348 363 435 491 505 404 359 310 337
1959 360 342 406 396 420 472 548 559 463 407 362 405
1960 417 391 419 461 472 535 622 606 508 461 390 432

> plot(AirPassengers,type="l") #Simple Line Plot
```

![](/assets/line plot.png)

```
> par(mfrow=c(3,1))
> head(iris)
Sepal.Length Sepal.Width Petal.Length Petal.Width Species
1 5.1 3.5 1.4 0.2 setosa
2 4.9 3.0 1.4 0.2 setosa
3 4.7 3.2 1.3 0.2 setosa
4 4.6 3.1 1.5 0.2 setosa
5 5.0 3.6 1.4 0.2 setosa
6 5.4 3.9 1.7 0.4 setosa

> barplot(iris$Petal.Length) #Creating simple Bar Graph
> barplot(iris$Sepal.Length,col = brewer.pal(3,"Set1"))
> barplot(table(iris$Species,iris$Sepal.Length),col = brewer.pal(3,"Set1")) #Stacked Plot
```

![](/assets/bar plot.png)

* Box plot

```
> data(iris)
> boxplot(iris$Sepal.Length~iris$Species,col=topo.colors(3))
```

![](/assets/boxplot.png)

* Scatter plot

```
plot(x=iris$Petal.Length) #Simple Scatter Plot
```

![](/assets/scatter plot.png)

**Advanced visualizations**

**ggplot2: **[http://ggplot2.tidyverse.org/reference/](http://ggplot2.tidyverse.org/reference/)

![](data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEAAkGBxMQEhUSExMWFhUXERkWFxcYFxgWFhYWFxsYFxgZGBoYHSggGB8lGxcYITIhJSkrLy4uGB8zODMsNyktLysBCgoKDg0OGxAQGzcmHyU3LjcvNzMvKy83MjEvKystKy0rKzctLS4wLjcrKy01Ky0rLTUyNzctKy83NTItLTctNf/AABEIANIAtQMBIgACEQEDEQH/xAAcAAEAAQUBAQAAAAAAAAAAAAAABgECBAUHCAP/xABGEAABAwIDBQUEBwYEBQUBAAABAAIDBBEFITEGEhNBYQciUXGBMkKRsiNSYnJzscEzNDVTdKFDgtHwFBYlouEXg5LS8Qj/xAAZAQEAAwEBAAAAAAAAAAAAAAAAAwQFAgH/xAAdEQEAAgMBAQEBAAAAAAAAAAAAAQIDBBESMUEh/9oADAMBAAIRAxEAPwDuKIiAiIgIiICIqEoKr41dWyFhkke1jALlziAB6lQ3antIp6W7IbTyjLI/RtPVw18h8QuS43tBU18g4r3PJNmRtBtfwYwa/mg6BtT2pAXjoxflxXD5Gn8z8FDcH22rKaUyCUv3nXe2QlzXf/U+Vlu9mOzOWa0lWTCzXhNP0rh9pwyZ5C56hTDGOzqimiayOPgOa2zZI9f84OT/AFQZmy231NW2Y48KU+445OP2HaHyyKlq867R7J1WHkmRu9FymZcs/wAw1j9cuq22y3aLUUlmS/TReDj32j7Lufkb+iDuiLUbP7S09c3ehkBNs2HJ7fNv6jJbdAREQEREBERAREQEREBERARYOL4vDSM4k0jWN5X1PRoGZPkuU7U9p8s146UGJmm+f2jvLkz8+qDom0u19NQC0j96S2Ubc3nz+qOpXINqtvKmtu0u4UP1GmwI+27V35dFq8FwSpxB54LC/PvyuJEYPPeefaPQX9F1TZfs7p6S0kv08wzu4fRsP2GfqblBz3ZnYeqrrPtwYf5jx3nD7DNT5mw811nZvZOmoB9Ey8hHelf3pHevIdBkt4iAqnl5KiuPLyQWOaCLEXB1BzBUC2n7M4ZryUpEEhzLLXhcfL3D1HwU+RB51raKpw+YCRr4ZAe64HJ3Vjxkfz6Ke7LdqTm2jrBvDTitHeH32jXzHwK6LiFBFUMMc0bZGHVrhcf+FzHabswey8lE7fbrwXnvD7jzr5O+KDrNBXxVDBJE9r2HQtNx6+B6FZK81YXi9TQSnhufFI322OFvR7DkR1+BXVtlu0yGotHUgQyab3+E4+fueuXVBP0VrHAgEG4OhGYKuQEREBERARFD9qe0Gmo7sYeNKPdae60/ad+gzQSyedsbS57g1oFySbADqSuc7U9qLI7x0g33acVw7g+6NXeZy81zzaPaqprnDivO6T3I2g7t+Qa0ZuOXUrebMdm9RU2kqSaeLXdyMzx+UY+Jz5IIzNUVNfPY8SeZ3Id4gfkxuXOwU+2Y7LgLSVzg468Bh7g6SO1f5ZDop7gmCQUTOHBGGDmRm5x8XOObitggsp6dsbAxjQ1oyDWiwHoFeq8vVUQEREBXHl5K1XHl5ILUREBERBqdo9mqavbuzxgkey8d2Rpt7rhmuTbT7AVNHd8d6iEZ7zR9K0fbYPa82/BdxdqrUHBtl9tamhsGP34r5xuN25a25sP+yF1/ZjbamrrNa7hy/wAt5AJ+6dHfmtbtRsDTVt5GjgzH/EYBZ3326O89fBckx/AajD5Gsm3buuY3sPdeG6lo1aR4cvEoPSaLiey3aVPT2jqLzR6XJ+kaOhPteR+K6zgmPQVrN+CQO8Ro5v3m6hBs0REHCdq+0Koq95jDwYc+6094j7bv0GS1uzWx9VX2cxvDhvnNICGkfYbq/wA8hne5WswloNTACLg1MYIOhG8MivSAFgQMgNB4II5svsXS0HeYziTWsZpM3no3kwdBZSS/RWoguv0S/RWogvvlpzVt+icvVUQVv0USx7b+npnmNjDK9ps7dIDGkajeOp8lu9o6l0VLPIz2mwvI87LgZK0tDUrm7a/yFDd2rYeRX7Lr+BdoFPUPEb2GFzjZpcQ5hJ0G8ND5qYE6Zcl5wC73szUulo6eR/tOgaT1NtU39SuHlqfJNLatm7FvsNnfol+ioizV9W/RL9FRUe4AEkgAC5JyAHiUH0ceipfoue4v2vUMLy2Nk04BsXxtG5l4FxG95hbvAduqKsjfIyXc4YvI2XuOYPEg6jqF3NLRHZh52Emv0XEf/wCgXfT0xa4XELxYHNp3muzHK4BUsqtq6rEnGDCmbsYJD6yQWY3kdwczr8OSzKHszoxG8VANTLIO/NIe/fxjPuWvySlvNuvZefqPGCMpM/tDX1HNb7DcUdE5skMu67Vpa6xy181Opew1hkBZWOEd8w6Jrn//ACFh8Qs/azZCmw3CpGwtJcZYi6V+cjjvAa+6LchYLvLOOf7V5HX1wDtTfubtRDxHC3fYQ2+vtA5X8lVc5oPe9P1RQvV2D/vUH9VH8wXo/wAV5wwf96g/qo/mXo/xQWoiICLV47i4pmiw3nu9kcrDmeijP/MlRe+83y3RZW8Onky19R8Vcu3jx28z9Tvl6r5VNQyNpe9wa1ouXONgB1Kitft5FBAHPje6Zz9xkTATvuIyseQWsptmavFHCbE3GOIG7KRhsPEcQj/floq96Wpbzb6sUvW9fVfimIbU1GJudTYZGDH7MtVICIwDk4MHM2v/AONVG8a2Fqqc91hmZbJ8Yz8i0m49LrsFHSMhYI42NYxosGtFgB5L7KbX2r4Jnz+os+vTNHLOCT4PJThklVHJFA6VrHSFvshxsctR5ld3pWMbGwR23AwBttN3lb0XxxTD46mJ8Mo3mPaWkfqOoUM2GxCSimdhFS4lzBvUsh/xIeTb+ITZ2r55j1+PMGvTDHKp6iIqywLn/bZiL4cPEbbgTzticQbdyxeR5Hdt6qa4ricNLGZZpGsYOZOvQDmegXOMblqtoWcKnhENIHh4nmBu9zc27jRy/wBfRd45iLRMvJ+OLErLwhrXTwh7Q9vHjBadHNc4Nc313v7LNxXZasppDHLTTAg6tY6RjvAtcwWN/QqZdmvZ9PJPHU1MTo4Y3CRrXiz5Hj2e7q1oOdzncBX73rFVSlLenbaanZE0MjaGMaLBrRYAeQX0RFmrirdVDu1j+GyfixfOFMW6qHdrH8Nk/Fi+cIOQUHven6olB73p+qILsH/eoP6qP5l6P8V5wwb96g/qo/mXpDeOaCxFdvFRnajbWGiIiF5qh2TII83EnTet7IQa7bFp44J0MYt6HNaNbjC8Cr6x5qa+bh3ZaOmYARHfO7jrf1WT/wApS3/aMt42N/gtvV3MUYoraeTDH2dTJOSbVjsS+GyMd6i9gQ1hOl7E2AI8DqpusPCMMbTMs3Mk95x1P+g6LO3is3bzRlyeq/Ghq4pxY/M/VqK7eKbxVZYWqCdrkcTYIZi4sqY5QadzfaJBu5p+zYXKnu8VyvtpY7iUrvc4Ug6b92n5QVLgpF7xEo8tprSZho5O0XEC6/FYOgjFvW5upFQdpU80YiZSmWrcbNDDaIj65vmLeH91zFSbs2a84jBuXy3y77m7Y39S1X82CnieRzijizX9xHU7wrYh88gqcUk48urYR+xj6W97/eqnDGgAAAAAWAGQA6BXbxTeKy2kq5Wq9ziqbxQWort4pvFBRuqh3ax/DZPxYvnCmbXG6hvayf8Apsn4sXzhBx+g970/VEoPe9P1RAws2qYT4VEZ/wC5d6ZiDwc7ELgmGfvEX9Qz5l3Aq1r0raJ7CrsWmsxyWnxvEsQrJnUlHGaeNtuJVPsciL/RAf8A7l6rb7LbH09AC5oMkzvbmf3pHHnmdFtMKvun72SzVBkr5tMQnpb1WJkREXDtXl6qiry9VRAREQFrtosEiroeDKDbVrhk5jho5p8VsVceXkvYmYnsPJiJjkuSTdlM4dZtREW31c1wdbqAbKbbH7IxYc0kEySvAD5CLZD3Wj3QpGilvnveOTKOuGlZ7ECIihSrnaq1XO1VqAiIgq3VQ7tY/hsn4sXzhTFuqh3ax/DZPxYvnCDkFB73p+qJQe96fqiBhQvUwjxqYx/3LvrMMNzci3TVcEwb96g/qo/mC9IW1XdMlqfHFsdbfXyjYGgAaBXKtj4JY+C4dqItXje0dLRW/wCJnZGToHHvEeNl8afayikhdUNqYjEwgPfvZMJ0DvC6Dd8vVUVGSBzA4HukbwPKxF7qOy7eYayThOrIg69vayv56IJGiwmYtA6YU4laZjHxAwG7jH9YdOqpHjNO6SWITM34ReVt7GMHQu8EGcvhiVY2CJ8zgS1kZebZmw1sOZWjp9vMOkk4bayIuvbXInTXRZ+137jUf0z/AMkF+z+MR1sDKiIODH3sHDddkbZhbFRHsnH/AEun/wA3zFbPGNr6GjduT1MbH/Vvdw8wNEG7RYOD4xBWN36eVkree6b28xyUN2022EU8EVPURgCfdqrAOdG1pFwSfZyug6E7VYc+JQxndfLG0+BeAVgR4vTYlHNFSVTXO4di+JwLot8ENd/Y/BaOm7K8PDN2WN8zyO9LI9xkJ8QeXogmjHgi4IIOhBuCqrm+wgfQ4lU4ZvufEI+LGDnu6Zj6twbWGV235rpNj4IDdVDu1j+GyfixfOFMmjNQ7tZH/TZPxYvnCDj9B73p+qJQe96fqiC7B/3qD+qj+Zej76rzhg/71B/VR/MF6P8AFBS6+NZUcON8h0Ywu+AuvqsfEKfixSR/Xjc34iyDnfZpg7K4S4nVNEskszgzfG8GNaSMgfDQdOpN8ftj2fhgpXVULRE530coZ3WytcDulzRkS05g+azeyPFGQwvw+ZwZNDM8bru7vAnO1/A/2IPNY/bXjMTqQ0rHB7/2j93MRsaDbeIyBcRYDnn4IMztGxCQUdHSROLXVTmMcQbHcsBbyJIv0upLh+x9HDBwP+Hjc3ds8uaCX5WJJUU7Sad7KegrGi4p3sL+jSGkHoLgC/K6nFDjlPNCJ2ys3C25JcBu+IcDoQg59slhopMclp2klkdM4R3Ny2M7rmsv4NuQOix48GFZjlZA8nglzZJmA24oYyMMY7xbvXJHTqVk7KYmyrx2aeP2HU7gw2I3mN3WhwvyJuQeYsVTD8VjptoKriuDWyWiDjkA/cjc0E8r3sgl+P7G0lTTuiEMbCGHhua0AtIGXmORByKi2yOKvmwarikJLqdskNySTugXAuczbS58FPMbxaKlhfNI4ABptmLuNsg0cySufbF0LmYNWzvFjUcWUdW2sCOh1HRB9MDxh1Fs62Zhs8Nc1h8HOcQD6Lddn2ykMNKyWSNr55mCSR7xvu72drnXz5nNRyiwx1Ts0GNBLgC8AanceSQOtlMuz/G46uihLXAvZG1j2g5gtFr+RGYKCJ7X0LcJr6Wtphw2yycOVjcmuuc8vCxJ6EdTe/tKw6FlVQFsTBxan6SzQOJct9v6yu7RakVtZR0EJ3ntm4klsw0C1720s25Pm3xC+3aqQyfDXnJranM+ABb+gugndHhUFOXcGGOPetvbjQ29tL21V9fWsgjdLI7dYxpc4nkAr6qqYxrpHPaGNbvFxIsG2vclc2lmdj09i7hYfE/m4NfO8aZHMD8vP2QzOzunfVVNTisjS0THhwg68NuV/LIet10K6xqV0TQ2OMsAADWtaRkBoAAshBc05qG9rP8ADZPxYvnCmLdVDu1j+GyfixfOEHIKD3vT9USg970/VEF2DfvUH9VH8y9H+K88Y3gdTQSjiscxwdvMeM2kg3Ba7Q2Uz2Y7US20dc240E7B1/xGD07zb88gg6ki+FFWRzsEkT2vY4XDmkEEeYX3QR3HNkaDEHF0sbXPHdc9jix/d0Di03yvz8VCu0TCKSlpWYdSRtbJUVDN4NJc8i9t551OZ59VJcS7OaaWV8zJamF8ji5/Cmc0OcdTa/RZmz2w1LRP4zQ+Sb+ZK4yPHlfQ9UG+dExsIZJu7m6GO3rbpyDbG+Wai7uzbCw/imnFtd0vdwrDxbfdsFIcewaGugdTztLo3kXAJabggg3HgRdRP/0upz3TU1hj/lmdxbbwtdBh7GltTjFZVRAcGOJsLSPZOmnwv5WPNY9BhsVVjWIwzMD43wgFp+6zMeB6roWD4RDRxCGBgYwZ2GpJ1LjqSfErEotm4YquWtaX8WVtnguuywAGTeWgQaKDsvoWvDncaVo0jkle9gHhYnMdFLa2gZLCYCLRujLCG92zTlYW0WQqnl5INfgeERUULaeEERsvbeJcczc5nVaDE+zmimkMreLA9xJdwJHRh1zc3ANszmpciDS7ObK0tADwI7Odk6RxL5HDWxcc7XJyX32hwGCvi4U7bgO3mkHdcxwyu0jTIkdQSFs0QRWl7P6SOCam3pnRzFhfvSO3u5m0NI9kdAsGTsow1xuWzH/35P8AVTp2qtQRTA+zyhopmTwtkEjL7pdI5w7wsciVK0RBVuqh3ax/DZPxYvnC2u0e1lNh4+lfd5F2xM70jvTkMxmbALke1W2lRiF2ECODeBETe8SQbgvdzOhsMgeZQaeg970/VFJNndhq2dhkEYY02txDul2uYGtkQdwrKOOZhjkY17Dq1wuCuZ7U9luslG7rwnH5HH8j8V1NEHmyirKvDJjw3PhkB77HA7jvvsOR8xY5arpuy/aTBUFsdSBTyk2BJvC8/Zf7pN9HW6XUyx3AKetZuTxh3g7R7fuu1HlouS7V9ms9OHPh+nitmLfSAc95vvDy+CDsYF/D4qu6uBbN7X1WHkNa7iRA2MMhNh47jtWeWYytkus7MbZ0tf3WO3JbXML7B48uTx1Fwgku7l6qm6qcvVUQXbqbqtRBduqpbp5KxVPLyQV3U3VaiC7dVN1UVssgaLuIA8Sg+rmqm6sOLEGP3nZta0X3nd0W8enr4hQTaftPjjvHRASv04rr8Fp+zzkPlllqEE6xXE4aWMyzyNjYObiBc8gBzPRct2m7TZZrx0YMLNOK4fSuH2WnKPzdn05qKtiq8TnBO/PMdPBgN/ZHsxjlf4krpWy3ZdHHaSrIkdrw2+wPvHV35eaDnuz2y1ViDyY2kguu+Z5Nr+LnHNx6Zrrmy2wFNR2e4caUe+4d1p+w3QeZzUshhaxoa1oa0CwAFgB0A0V6AiIgIiICIiCL7UbD01ddxbw5f5jBmfvDR35rkO02xtTQHee0uYDdsrL2B8bjOM/Behla9gcCCAQRYg5gjqEHEtme0qentHUgzxfXFhM0flINfA+a6pguNQVjOJBI17edvaaeYc3VpUZ2p7MoZ7yUxEUmu5/huP5s9Mui5dV0FXhs9zxIJRo9vvAdfZkb0N9eSD0Mi5nsz2otNo65oYdOOwfRnq9urPPMdV0innbI0PY4OaRcOabg+RCD6Kp5eSoqnl5IKIsWuxBkI7xueTRmT0Ue2lxyKnAfUShjb3ZGBeR4tlusGbjmQb5ZXQbmpxSztxjd46AjPvcxbnYW+Kim0+2FPTkteeLNb9jGfYyt33+zG06211tdQfHdtZ6gOZCDTxG97G87wfryD2fJvxX02V2Bqayzt3hQk333D2r6lrdXE+P90GtxvH6rEXBsh7hNm08YPDHK1tZD55aZBS3ZbswlltJVkxM14Y/aEdeTPzXQ9m9kqagH0bLvtnI7N58vqjoFv0GDhOEw0rOHDG1jemp6uOpPms5EQEREBERAREQEREBERAWLiOHxVDDHKxr2nk4X9R4HqFlIg5JtT2WuZeSjO8NeE498fddo7yOfmoVhOMVeGSEROdGQe/C8HcPjdh9k9RbXmvSC020OzNNXNtMwb1u68ZPb5Hn5HJBGtl+0Onq7Ry/QTHLdce48/YfofI5qRbQVXCh3zMyFoHee+wAb069Oa5LtV2d1FJd7Bx4fFo7zR9pn6j+yjUEVRVujhBlmLRaNhLn7o6A6eZ+KCW43t9YubQstfJ1RICXG38uM6DWxdp4FR7BsAqsRlLmB8jie/M85ePeeflHoFP8AZbstAtJWG514TTl/ncNfIfFdKpaVkTQyNrWNAsGtAAHoEEP2W7Oaels+W00ozuR9G0/Zbz8z/ZTUBVRAREQEREBERAREQEREBERAREQEREBERAWDQUccb5XMjY0uf3i1oaXZDUgZoiDOREQEREBERAREQEREBERB/9k=)

* **The Anatomy of a Plot**

![](/assets/ggplot anatomy.png)

plot heatmap using ggplots

```
> source("https://bioconductor.org/biocLite.R")
> biocLite("ggplot2")
> library(ggplot2)

> data <- read.table("~/Destop/examples/homework/plotHeatmap/R.heatmap.txt")
> head(data[,1:4])
X01005 X03002 X04006 X08001
1007_s_at 7.623562 7.916954 6.816397 7.543907
HIF1A 8.063428 8.126621 5.739973 8.126982
TNK2 8.654172 8.521821 7.854585 8.795978
ITGAE 6.117544 6.588648 8.039748 5.995374
XPA 4.941786 4.768769 3.312243 5.307898
MME 10.775454 10.391383 8.006183 10.957681

> hc<-hclust(dist(data))
> rowInd<-hc$order
> hc<-hclust(dist(t(data)))
> colInd<-hc$order
> data.m<-data[rowInd,colInd] #聚类分析的作用是为了色块集中，显示效果好。如果本身就对样品有分组，基因有排序，就可以跳过这一步。

> library(rescale)
> data.m<-apply(data.m,1,rescale) #以行为基准对数据进行变换，使每一行都变成［0,1］之间的数字。变换的方法可以是scale,rescale等等，按照自己的需要来变换。

> data.m<-t(data.m) #变换以后转置了。
> coln<-colnames(data.m)
> rown<-rownames(data.m) #保存样品及基因名称。因为geom_tile会对它们按坐标重排，所以需要使用数字把它们的序列固定下来。

> colnames(data.m)<-1:ncol(data.m)
> rownames(data.m)<-1:nrow(data.m)
> library(reshape2)
> data.m <- melt(as.matrix(data.m)) #转换数据成适合geom_tile使用的形式
> head(data.m)
Var1 Var2 value
1 1 1 0.1898007
2 2 1 0.6627467
3 3 1 0.5417057
4 4 1 0.4877054
5 5 1 0.5096474
6 6 1 0.2626248

> base_size<-12 #设置默认字体大小，依照样品或者基因的多少而微变。
> ggplot(data.m, aes(Var2, Var1)) + geom_tile(aes(fill = value), colour = "white") + scale_fill_gradient(low = "white", high = "steelblue") + theme_bw()
```

![](/assets/heatmap.png)

### Homework

**level 1: **type the code in your computer and understand the meaning for each command

**level 2:** create one heatmap using function "heatmap.2" in package "gplots" \([https://www.rdocumentation.org/packages/gplots/versions/3.0.1/topics/heatmap.2\](https://www.rdocumentation.org/packages/gplots/versions/3.0.1/topics/heatmap.2%29%29\) or package "pheatmap" \([https://github.com/raivokolde/pheatmap](https://github.com/raivokolde/pheatmap%29%29\)

download link: [Week\_2\_files/homework/plotHeatmap.zip](Week_2_files/homework/plotHeatmap.zip)

**level 3: **create your own plots using other packages, like **plotly**\([https://plot.ly/r/](https://plot.ly/r/%29%29\), **ggvis**\([http://ggvis.rstudio.com/](http://ggvis.rstudio.com/%29%29\)

download link: [Week\_2\_files/homework/plotHeatmap.zip](Week_2_files/homework/plotHeatmap.zip)

### Reference

[http://sape.inf.usi.ch/quick-reference/ggplot2](http://sape.inf.usi.ch/quick-reference/ggplot2)

[http://tutorials.iq.harvard.edu/R/Rgraphics/Rgraphics.html](http://tutorials.iq.harvard.edu/R/Rgraphics/Rgraphics.html)

[https://www.analyticsvidhya.com/blog/2015/07/guide-data-visualization-r/](https://www.analyticsvidhya.com/blog/2015/07/guide-data-visualization-r/)


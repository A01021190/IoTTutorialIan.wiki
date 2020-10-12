Transformación de una imagen a color en escala de grises sin MALLOC:
Transformación de una imagen a color en escala de grises con MALLOC:

`#include <stdio.h>`
`#include <stdlib.h>`
`#include <omp.h>`
`#define NUM_THREADS 6`

`unsigned char *mImg;`
`unsigned char *mRes;`

`int main()`
`{`
    `FILE *image, *outputImage, *lecturas;`
    `mImg = (unsigned char*)malloc(927361*3*sizeof(unsigned char));`
    `mRes = (unsigned char*)malloc(927361*3*sizeof(unsigned char));`
    `image = fopen("sample.bmp","rb");          //Imagen original a transformar`
    `outputImage = fopen("img2_dd.bmp","wb");    //Imagen transformada`
    `unsigned char r, g, b;               //Pixel`
    `int j=0;`
    `int k=927361*3;`
    `for(int i=0; i<54; i++) fputc(fgetc(image), outputImage);`

    `while(!feof(image)){`
      `*(mImg + j)=fgetc(image);`
      `j++;`
    `}`
       `//Copia cabecera a nueva imagen`
`#pragma omp parallel`
`{`
  `#pragma omp for ordered`

        `for(int i=0; i<927361*3;i+=3){                                        //Grises`
         `b = *(mImg+i+2);`
         `g = *(mImg+i+1);`
         `r = *(mImg+i);`

         `unsigned char pixel = 0.21*r+0.72*g+0.07*b;`

         `#pragma omp ordered`
         `{`
         `*(mRes+i+2) = r;`
         `*(mRes+i+1) = g;`
         `*(mRes+i) = b;`
         `k-=3;`
        `}`
          
       `}`
  `}`
  `int l=0;`
  `for(int i = 927361*3; i > 0; i--){`
        `fputc(*(mRes + l), outputImage);`
        `l++;`
    `}`
    `free(mImg);`
    `free(mRes);`
    `fclose(image);`
    `fclose(outputImage);`
    `return 0;`
`}`

# RASTGELE-DEGERLERLE-SICAKLIK-VE-BASINC-TAKIBI-YAPAN-SIMULASYON.


   	#include <stdio.h>
#include <stdlib.h>  //rand
#include <time.h> //time
#include<string.h>

void sicaklik (){
srand(time(0));
   int sicaklik = 0 + (rand() % 40);
printf("%d\n",sicaklik);
if(sicaklik>10 && sicaklik<30){


printf("İDEAL ISI ARALIKLARI\n");


}else if(sicaklik>0 && sicaklik<10){

    printf("DÜŞÜK ISI UYARISI\n\a");
}else if(sicaklik>30 && sicaklik<40){

    printf("YÜKSEK ISI UYARISI\n\a");
}

}
void basinc(){

srand(time(0));
	int basinc = 0 + (rand() % 150);
     printf(" %d\n",basinc);

    if(basinc>80 && basinc<120){

        printf("İDEAL BASINÇ\n");
    }else if(basinc>0 && basinc<80){

        printf("DÜŞÜK BASINÇ UYARISI.\n\a");
    }else if(basinc>120 && basinc<150){
        printf("YÜKSEK BASINÇ UYARISI.\n\a");
    }



}

int main(){
while(1){

basinc();
sicaklik();
}
return 0;
}


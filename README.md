// Online C compiler to run C program online
#include <stdio.h>

int main() {
   int choice;
   int arr[100];
   int n,i,j;
   int sum = 0;
   int avg;
   int min;
   int max;
   int sortchoice;
   int temp;
   int key;
   int issorted=0;
   int valuesearch;
   int searchchoice;
   int found = 0;
   int mid;
   int left = 0;
   int right = n-1;
   int index;
   int value;
   do{
       printf("\n************MENU**************\n");
       printf("\n1.Nhap gia tri n phan tu");
       printf("\n2.In ra gia tri cac phan tu cua mang");
       printf("\n3.tinh va in tong,trung binh cong cac phan tu cua mang");
       printf("\n4.In ra gia tri lon nhat va nho nhat cua mang");
       printf("\n5.Sap xep mang");
       printf("\n6.tim kiem phan tu theo gia tri nhap vao tu ban phim");
       printf("\n7.xoa phan tu theo chi so phan tu nhap tu ban phim");
       printf("\n8.chen 1 phan tu vao mang voi chi so va gia tri nhap tu ban phim");
       printf("\n9.xoa cac phan tu co gia tri bang gia tri nhap tu ban phim");
       printf("\n10.Thoat");
       printf("\nNhap lua chon:");
       scanf("%d",&choice);
       switch(choice){
            case 1:
                printf("Nhap gia tri n phan tu:");
                scanf("%d",&n);
                break;
            case 2:
                for (i=0;i<n;i++){
                printf("arr[%d]",i);
                scanf("%d",&arr[i]);
            }
                break;
            case 3:
                for (i=0;i<n;i++){
                    sum += arr[i];
                }
                avg = sum/n;
                printf("\nTong cua cac phan tu trong mang = %d",sum);
                printf("\nTrung binh cong cac phan tu trong mang = %d",avg);
                break;
            case 4:
                max = arr[0];
                min = arr[0];
                for (i=1;i<n;i++){
                    if (arr[i]>max){
                        max = arr[i];
                    }
                    if (arr[i]<min) {
                        min = arr[i];
                    }
                    }
                    printf("Gia tri lon nhat trong mang la %d\n",max);
                    printf("gia tri nho nhat trong mang la %d\n",min);
                break;   
            case 5:
                printf("\n1.bubble sort");
                printf("\n2.selection sort");
                printf("\n3.inserttion sort");
                printf("\nchon kieu sap xep:");
                scanf("%d",&sortchoice);
                switch(sortchoice){
                    case 1:
                        for (int i =0;i<n-1;i++){
                            for(int j=0;j<n-i-1;j++){
                                if (arr[j]>arr[j+1]){
                                    temp = arr[j];
                                    arr[j] = arr[j+1];
                                    arr[j+1] = temp;
                                }
                            }
                        }
                        printf("mang sau khi duoc sap xep la:\n");
                        for (i =0;i<n;i++){
                            printf("%d ",arr[i]);
                        }
                        break;
                    case 2:
                        for (int i =0;i<n;i++){
                            min = i;
                            for(j= i+1;j<n;j++){
                                if (arr[j]>arr[min]){
                                    min=j;
                                }
                                    temp = arr[i];
                                    arr[i] = arr[min];
                                    arr[min] = temp;
                            }
                        }
                        printf("mang sau khi duoc sap xep la:");
                        for (i=0;i<n;i++){
                            printf("%d ",arr[i]);
                        }
                        break;
                    case 3:
                        for (i=0;i<n;i++){
                            int key = arr[i];
                            j=i-1;
                        while(j>=0 && arr[j]>key){
                            arr[j+1] = arr[j];
                            j--;
                            }
                        arr[j+1] = key;
                        }
                        printf("mang sau khi duoc sap xep la:\n");
                        for(i=0;i<n;i++){
                            printf("%d ",arr[i]);
                        }
                        break;
                }
                issorted=1;
                break;
            case 6:
                printf("\n1.Linear Search");
                printf("\n2.Binary Search");
                printf("\nNhap cach tim:");
                scanf("%d",&searchchoice);
                switch(searchchoice){
                    case 1:
                        printf("nhap gia tri can tim trong mang:");
                        scanf("%d",&valuesearch);
                        for (i=0;i<n;i++){
                            if (arr[i] == valuesearch){
                            printf("Gia tri %d duoc tim thay o vi tri %d",valuesearch,i);
                            found =1;
                            }
                            
                        }
                        if (found == 0){
                            printf("Khong tim thay gia tri %d",valuesearch);
                        }
                        break;
                    case 2:
                         if (issorted ==1){
                              printf("nhap gia tri can tim trong mang:");
                             scanf("%d",&valuesearch);
                             left =0;
                             right = n-1;
                             while (left<=right){
                                 mid = left +(right-left)/2;
                                 if(arr[mid]==valuesearch){
                                     printf("tim thay gia tri %d tai vi tri %d",valuesearch,mid);
                                     found =1;
                                     break;
                                 }else if(arr[mid]>valuesearch){
                                     left = mid +1;
                                 }else {
                                     right =mid -1;
                                 }
                            }
                                 if (!found){
                                     printf("khong tim thay gia tri %d",valuesearch);
                                 }
                         }else {
                                 printf("Mang chua duoc sap xep");
                        }
                }
                        break;
            case 7:
                printf("nhap gia tri can xoa:");
                scanf("%d",&index);
                if(index <0||index >n){
                    printf("gia tri khong hop le");
                }else {
                    for(i=index;i<n-1;i++){
                        arr[i]=arr[i+1];
                    }
                    n--;
                    printf("mang sau khi xoa la:");
                    for (int i=0;i<n;i++){
                        printf("%d ",arr[i]);
                    }
                }
                break;

            case 8:
                printf("Nhap gia tri can chen:");
                scanf("%d",&value);
                printf("\nnhap vi tri can chen:");
                scanf("%d",&index);
                if (index < 0 || index > n){
                    printf("chi so khong hop le\n");
                }else {
                    for (i=n;i>index;i--) {
                        arr[i] = arr[i-1];
                    }
                    arr[index] = value;
                    n++;
                }
                printf("\nmang sau khi chen la:");
                for (i=0;i<n;i++){
                    printf("%d ",arr[i]);
                }
                break;
            case 9:
                break;
            case 10:
                    printf("thoat chuong trinh");
                    return 0;
                break;    
            default:
                printf("vui long nhap so tu 1-10");
                }
       
   }while (1);

    return 0;
}

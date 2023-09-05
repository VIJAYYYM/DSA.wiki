#include<stdio.h>
int n,pass=0;
void quicksort(int a[15],int f,int l)
{
int p,z,i,j,temp;
if(f<l)
{
    p=f;
i=f+1;
j=l;
while(i<=j)
{
while(a[i]<=a[p])
i++;
while(a[j]>a[p])
j--;
if(i<j)
{
temp=a[i];
a[i]=a[j];
a[j]=temp;
}
}
temp=a[p];
a[p]=a[j];
a[j]=temp;
printf("Pass %d:  ",pass+1);
for(z=0;z<n;z++)
{  
printf("%d \t",a[z]);
}
pass++;
printf("\n");
   quicksort(a,f,j-1);
quicksort(a,j+1,l);
}
}
int main()
{
int i,a[15];
printf("\nEnter total no. of elements: ");
scanf("%d",&n);
printf("\n Enter the values \n");
for(i=0;i<n;i++)
{
printf("a[%d]:",i);
scanf("%d",&a[i]);
}
quicksort(a,0,n-1);
printf("\nSorted Order:\n");
for(i=0;i<n;i++)
{
printf(" %d\n",a[i]);
}
}
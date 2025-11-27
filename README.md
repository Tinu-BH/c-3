# c-3
Swapping 2 numbers
#include <stdio.h>

int main()
{
	int a, b;
	scanf("%d", &a);
	scanf("%d", &b);
	a= a+b;
	b= a-b;
	a= a-b;
	printf("A=%d", a);
	printf("B=%d", b);
	return 0;
}

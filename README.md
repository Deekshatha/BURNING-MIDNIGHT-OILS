#include <stdio.h>
#include <string.h>

int main()
{
    char str[100];
    char *ptr;

    printf("Enter a string: ");
    scanf("%s", str);

    ptr = str;

    printf("Original String: %s\n", ptr);

    printf("Length of String: %lu\n", strlen(ptr));

    strrev(ptr);

    printf("Reversed String: %s\n", ptr);

    return 0;
}

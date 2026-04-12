#include <stdio.h>
#include <math.h>


int isPrime(int num) {
    if (num <= 1) return 0; 
    if (num == 2) return 0;
    if (num % 2 == 0) return 0; 

    // 
    for (int i = 3; i <= sqrt(num); i += 2) {
        if (num % i == 0) {
            return 0; // Not prime if divisible
        }
    }
    return 1; // Otherwise, it is prime
}
int main() {
printf("25331A05E9\n");
    printf("Prime numbers from 1 to 100 are:\n");
    for (int i = 1; i <= 100; i++) {
        if (isPrime(i)) {
            printf("%d ", i);
        }
    }
    printf("\n");
    return 0;
}

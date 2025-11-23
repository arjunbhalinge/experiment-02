#include <stdio.h>

int main() {
    int runs, balls;
    float strikeRate;

    printf("Enter total runs scored by the batsman: ");
    scanf("%d", &runs);

    printf("Enter total balls faced by the batsman: ");
    scanf("%d", &balls);

    printf("Enter strike rate: ");
    scanf("%f", &strikeRate);

    if (balls > 0) {

        if (strikeRate >= 150) {
            printf("Performance: Better\n");
        } 
        else if (strikeRate >= 100) {
            printf("Performance: Good\n");
        } 
        else if (strikeRate >= 50) {
            printf("Performance: Average\n");
        } 
        else if (strikeRate >= 10) {
            printf("Performance: Poor\n");
        } 
        else {
            printf("Performance: Very Poor\n");
        }

    } else {
        printf("No balls faced.\n");
    }

    return 0;
}

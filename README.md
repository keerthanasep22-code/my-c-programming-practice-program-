#include <stdio.h>
#define N 50
const char *cat[] = {"Food", "Travel", "Education"};

int main(void) {
    float amt[N], catTotal[3] = {0}, total = 0, max;
    int type[N], n, maxIdx = 0;
    printf("How many expenses (max %d)? ", N);
    if (scanf("%d", &n) != 1 || n < 1 || n > N) { printf("Invalid count\n"); return 1; }
    for (int i = 0; i < n; i++) {
        printf("Expense %d amount: ", i + 1);
        scanf("%f", &amt[i]);
        printf("Category (1-Food 2-Travel 3-Education): ");
        scanf("%d", &type[i]);
        if (type[i] < 1 || type[i] > 3) { printf("Invalid, try again\n"); i--; continue; }
        catTotal[type[i] - 1] += amt[i];
        total += amt[i];
    }
    max = amt[0];
    for (int i = 1; i < n; i++) if (amt[i] > max) { max = amt[i]; maxIdx = i; }
    for (int c = 0; c < 3; c++) printf("%-10s: %.2f\n", cat[c], catTotal[c]);
    printf("Total: %.2f | Average: %.2f\n", total, total / n);
    printf("Highest: %.2f (%s)\n", max, cat[type[maxIdx] - 1]);
    return 0;
}
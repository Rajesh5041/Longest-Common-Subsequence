#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */   
#define MAXN 1005
int dp[MAXN][MAXN];
int max(int a, int b) {
    return (a > b) ? a : b;
}
int main() {
    char s1[MAXN], s2[MAXN];
    scanf("%s %s", s1, s2);
 
    int m = strlen(s1);
    int n = strlen(s2);
 
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (s1[i - 1] == s2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
            } else {
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }
 
    printf("%d\n", dp[m][n]);

    return 0;
}

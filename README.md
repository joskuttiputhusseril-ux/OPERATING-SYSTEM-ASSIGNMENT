#include <stdio.h>

int main() {
    int n, i, time = 0, completed = 0, min, shortest;
    int at[20], bt[20], rt[20], wt[20], tat[20];
    float avg_wt = 0, avg_tat = 0;
    char pid[20][10];

    printf("Enter number of processes:\n");
    scanf("%d", &n);

    for(i = 0; i < n; i++) {
        printf("Enter AT and BT for P%d:\n", i+1);
        scanf("%d %d", &at[i], &bt[i]);
        rt[i] = bt[i];

        sprintf(pid[i], "P%d", i+1);
    }

    while(completed < n) {
        min = 9999;
        shortest = -1;

        for(i = 0; i < n; i++) {
            if(at[i] <= time && rt[i] > 0 && rt[i] < min) {
                min = rt[i];
                shortest = i;
            }
        }

        if(shortest == -1) {
            time++;
            continue;
        }

        rt[shortest]--;

        if(rt[shortest] == 0) {
            completed++;
            int finish_time = time + 1;

            tat[shortest] = finish_time - at[shortest];
            wt[shortest] = tat[shortest] - bt[shortest];

            avg_wt += wt[shortest];
            avg_tat += tat[shortest];
        }

        time++;
    }

    printf("\nWaiting Time:\n");
    for(i = 0; i < n; i++) {
        printf("%s %d\n", pid[i], wt[i]);
    }

    printf("\nTurnaround Time:\n");
    for(i = 0; i < n; i++) {
        printf("%s %d\n", pid[i], tat[i]);
    }

    printf("\nAverage Waiting Time: %.1f\n", avg_wt / n);
    printf("Average Turnaround Time: %.1f\n", avg_tat / n);

    return 0;
}

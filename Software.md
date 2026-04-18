# Teamno-16-Kernel-Knights
Task Starvation Detection System
#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>
#include <unistd.h>
#include <sys/neutrino.h>
#include <sched.h>
#include <stdint.h>
#include <string.h>

#define NUM_LOW_TASKS 3
#define WAIT_THRESHOLD 1000000000ULL

#define HIGH_PRIO 25
#define MED_PRIO  15
#define LOW_PRIO  10
#define BOOST_PRIO 22
#define MONITOR_PRIO 20
#define HOG_PRIO 30

// --- Control for the 10-line requirement ---
volatile int lines_printed = 0;
volatile int hog_active = 0;

volatile uint64_t last_run_time[NUM_LOW_TASKS];
volatile int is_starving[NUM_LOW_TASKS] = {0};
int starvation_count[NUM_LOW_TASKS] = {0};
int channel_id[NUM_LOW_TASKS];

uint64_t get_time() {
    return ClockCycles();
}

void* high_task(void* arg) {
    while(1) {
        // Only print if under 10 lines OR if the hog has already started
        if (lines_printed < 10 || hog_active) {
            printf("[Time:%llu] HIGH running\n", get_time());
            if (!hog_active) lines_printed++;
        }
        usleep(200000);
    }
    return NULL;
}

void* medium_task(void* arg) {
    while(1) {
        if (lines_printed < 10 || hog_active) {
            printf("[Time:%llu] MEDIUM running\n", get_time());
            if (!hog_active) lines_printed++;
        }
        usleep(300000);
    }
    return NULL;
}

void* hog_task(void* arg) {
    hog_active = 1; // Resumes the printing for High/Med tasks
    printf("\nCPU HOG STARTED\n\n");
    while(1) {
        for(volatile int i = 0; i < 1000000; i++);
        sched_yield();
    }
    return NULL;
}

void* low_task(void* arg) {
    int id = *(int*)arg;
    char msg[20];
    int rcvid;
    channel_id[id] = ChannelCreate(0);
    while(1) {
        rcvid = MsgReceive(channel_id[id], msg, sizeof(msg), NULL);
        if(rcvid > 0) {
            printf("[Time:%llu] LOW TASK %d EXECUTING \n", get_time(), id);
            last_run_time[id] = get_time();
            MsgReply(rcvid, 0, "OK", 3);
        }
    }
    return NULL;
}
void* monitor_task(void* arg) {
    pthread_t* low_threads = (pthread_t*)arg;
    struct sched_param param;
    int coid[NUM_LOW_TASKS];
    char msg[] = "RUN";
    char reply[10];
    sleep(1);

   for(int i = 0; i < NUM_LOW_TASKS; i++) {
        coid[i] = ConnectAttach(0, 0, channel_id[i], _NTO_SIDE_CHANNEL, 0);
    }
    while(1) {
        for(int i = 0; i < NUM_LOW_TASKS; i++) {
            uint64_t current_time = get_time();
            uint64_t wait_time = current_time - last_run_time[i];
        if(wait_time > WAIT_THRESHOLD && !is_starving[i]) {
                printf("\nSTARVATION DETECTED (Task %d)\n", i);
                is_starving[i] = 1;
                starvation_count[i]++;
                param.sched_priority = BOOST_PRIO;
                pthread_setschedparam(low_threads[i], SCHED_RR, &param);
                printf("Boosted LOW TASK %d\n", i);
                MsgSend(coid[i], msg, sizeof(msg), reply, sizeof(reply));
            }
            if(is_starving[i]) {
                usleep(500000); // Wait 0.5s instead of 1s for better log flow
                param.sched_priority = LOW_PRIO;
                pthread_setschedparam(low_threads[i], SCHED_RR, &param);
                is_starving[i] = 0;
                last_run_time[i] = get_time();
                printf("Restored LOW TASK %d\n", i);
                printf("Starvation Count = %d\n", starvation_count[i]);
                printf("SYSTEM NORMAL\n\n");
            }
        }
        usleep(200000);
    }
    return NULL;
}
int main() {
    pthread_t high_thread, med_thread, hog_thread, monitor_thread;
    pthread_t low_threads[NUM_LOW_TASKS];
    struct sched_param param;
    int ids[NUM_LOW_TASKS] = {0, 1, 2};
    printf("\nTASK STARVATION DETECTION SYSTEM\n\n");
    for(int i = 0; i < NUM_LOW_TASKS; i++) {
        last_run_time[i] = get_time();
        pthread_create(&low_threads[i], NULL, low_task, &ids[i]);
    }
    pthread_create(&high_thread, NULL, high_task, NULL);
    pthread_create(&med_thread, NULL, medium_task, NULL);
    // Initial silent period while High/Med hit their 10-line limit
    sleep(3);
    pthread_create(&hog_thread, NULL, hog_task, NULL);
    pthread_create(&monitor_thread, NULL, monitor_task, low_threads);
    // Set Priorities
    param.sched_priority = HIGH_PRIO;
    pthread_setschedparam(high_thread, SCHED_RR, &param);
    param.sched_priority = MED_PRIO;
    pthread_setschedparam(med_thread, SCHED_RR, &param);
    param.sched_priority = HOG_PRIO;
    pthread_setschedparam(hog_thread, SCHED_RR, &param);
    param.sched_priority = MONITOR_PRIO;
    pthread_setschedparam(monitor_thread, SCHED_RR, &param);
    param.sched_priority = LOW_PRIO;
    for(int i = 0; i < NUM_LOW_TASKS; i++) {
        pthread_setschedparam(low_threads[i], SCHED_RR, &param);
    }
    pthread_join(high_thread, NULL);
    pthread_join(med_thread, NULL);
    pthread_join(hog_thread, NULL);
    return 0;
}

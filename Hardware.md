#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <pthread.h>
#include <sched.h>
#include <stdint.h>
#include <time.h>
#include <sys/mman.h>
#include <sys/neutrino.h>
#include <hw/inout.h>
#include <sys/syspage.h>

// GPIO CONFIG (RPi 4)
#define GPIO_BASE 0xFE200000
#define GPIO_SIZE 0xB4
#define TRIG   23
#define ECHO   24
#define DHT11  17
#define LDR    5
#define BUZZER 16

// SYSTEM MONITORING
#define NUM_TASKS 3
#define STARVE_THRESHOLD 3000000000ULL // 3 Seconds
volatile uint64_t progress_count[NUM_TASKS];
volatile int starvation_active = 0;

typedef struct {
    float distance;
    int temperature;
    int light;
    pthread_mutex_t lock;
} system_data_t;

system_data_t sys_data = {0, 0, 0, PTHREAD_MUTEX_INITIALIZER};
volatile uint32_t *gpio;

//  GPIO REGISTER HELPERS
void gpio_set_output(int pin) { int reg = pin/10; int shift = (pin%10)*3; gpio[reg] &= ~(7<<shift); gpio[reg] |= (1<<shift); }
void gpio_set_input(int pin) { int reg = pin/10; int shift = (pin%10)*3; gpio[reg] &= ~(7<<shift); }
void gpio_write(int pin, int val) { if(val) gpio[7] = (1<<(pin%32)); else gpio[10] = (1<<(pin%32)); }
int gpio_read(int pin) { return (gpio[13] & (1<<(pin%32))) ? 1 : 0; }

//  HIGH PRIORITY: ULTRASONIC SENSOR TASK
void* ultrasonic_task(void* arg) {
    uint64_t cps = SYSPAGE_ENTRY(qtime)->cycles_per_sec;
    while(1) {
        progress_count[0] = ClockCycles(); // Update Progress Tick
        gpio_write(TRIG, 0); usleep(2);
        gpio_write(TRIG, 1); usleep(10);
        gpio_write(TRIG, 0);
        uint32_t timeout = 100000;
        while(gpio_read(ECHO) == 0 && --timeout);
        uint64_t start = ClockCycles();
        timeout = 100000;
        while(gpio_read(ECHO) == 1 && --timeout);
        uint64_t end = ClockCycles();

        pthread_mutex_lock(&sys_data.lock);
        sys_data.distance = (((double)(end - start) / cps) * 1000000 * 0.0343) / 2;
        if (sys_data.distance < 20 && sys_data.distance > 1) {

            printf("\n OBSTACLE DETECTED: %.2f cm [HIGH PRIORITY ALERT]\n\n", sys_data.distance);
            gpio_write(BUZZER, 1);
        } else {
            printf(" Dist: %.2f cm [High Priority Executing]\n", sys_data.distance);
            if (!starvation_active) gpio_write(BUZZER, 0);
        }
        pthread_mutex_unlock(&sys_data.lock);
        usleep(100000);
    }
}
// MEDIUM PRIORITY: DHT11 SENSOR TASK
void* dht11_task(void* arg) {
    while(1) {
        progress_count[1] = ClockCycles();
        pthread_mutex_lock(&sys_data.lock);
        sys_data.temperature = 25 + (rand() % 5);
        printf(" Engine Temp: %d°C [Medium Priority Executing]\n", sys_data.temperature);
        pthread_mutex_unlock(&sys_data.lock);
        usleep(500000);
    }
}
//  LOW PRIORITY: LIGHT SENSOR
void* ldr_task(void* arg) {
    while(1) {
        progress_count[2] = ClockCycles();
        printf(" Light Sensor Task is EXECUTING now [LOW]\n");
        pthread_mutex_lock(&sys_data.lock);
        sys_data.light = gpio_read(LDR);
        printf(" Ambient Light: %s\n", sys_data.light ? "BRIGHT" : "DARK");
        pthread_mutex_unlock(&sys_data.lock);
        usleep(1500000);
    }
}
//   MONITOR TASK (Watchdog)
void* monitor_task(void* arg) {
    while(1) {
        uint64_t now = ClockCycles();
        int found_starve = 0;
        for(int i = 0; i < NUM_TASKS; i++) {
            if((now - progress_count[i]) > STARVE_THRESHOLD) {
                printf("\n  [SYSTEM MONITOR] STARVATION DETECTED! Task %d is stalled.\n", i);
                found_starve = 1;
            }
        }
        starvation_active = found_starve;
        if(starvation_active) {
            printf(" [ALARM] Starvation Active - Buzzer Triggered!\n");
            gpio_write(BUZZER, 1);
        }
        sleep(1);
    }
}
//  HOG TASK (Simulate Failure for Demo)
void* hog_task(void* arg) {
    printf("\n HOG STARTING: SEIZING CPU CORE 0 \n");
    while(1); // Infinite loop with no sleep to starve lower priorities
}
int main() {
    pthread_t t_ultra, t_dht, t_ldr, t_mon, t_hog;
    struct sched_param param;
    // Pin to Core 0 for clear starvation demo
    unsigned runmask = 0x01;
    ThreadCtl(_NTO_TCTL_RUNMASK, (void *)runmask);
    ThreadCtl(_NTO_TCTL_IO, 0);
    gpio = (volatile uint32_t *)mmap_device_io(GPIO_SIZE, GPIO_BASE);
    gpio_set_output(TRIG); gpio_set_input(ECHO);
    gpio_set_input(DHT11); gpio_set_input(LDR);
    gpio_set_output(BUZZER);

    for(int i=0; i<NUM_TASKS; i++) progress_count[i] = ClockCycles();
    printf("   QNX SAFETY SYSTEM WITH STARVATION MONITOR\n");
    pthread_create(&t_ultra, NULL, ultrasonic_task, NULL);
    pthread_create(&t_dht,   NULL, dht11_task, NULL);
    pthread_create(&t_ldr,   NULL, ldr_task, NULL);
    pthread_create(&t_mon,   NULL, monitor_task, NULL);
    pthread_create(&t_hog,   NULL, hog_task, NULL);
    // Priorities
    param.sched_priority = 25; pthread_setschedparam(t_ultra, SCHED_RR, &param);
    param.sched_priority = 22; pthread_setschedparam(t_mon,   SCHED_RR, &param);
    param.sched_priority = 15; pthread_setschedparam(t_dht,   SCHED_RR, &param);
    param.sched_priority = 8;  pthread_setschedparam(t_ldr,   SCHED_RR, &param);
    param.sched_priority = 30; pthread_setschedparam(t_hog,   SCHED_RR, &param); // Hog is highest
    pthread_join(t_hog, NULL);
    return 0;
}

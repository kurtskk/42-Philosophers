This project has been created as part of the 42 curriculum by kgagliar.

# philosophers

## Description

philosophers is a Concurrency project from the 42 curriculum. The goal is to simulate the classic Dining Philosophers Problem — a set of philosophers sitting at a round table, each needing two forks to eat, with only one fork between each pair. The challenge is to prevent deadlocks, race conditions, and starvation while keeping the simulation accurate and thread-safe.

The project enforces understanding of threads, mutexes, timing, and the pitfalls of concurrent programming.

## Project Structure

```
philosophers/
├── include/
│   └── philo.h           # Structs, defines, and all function prototypes
├── src/
│   ├── main.c            # Argument validation and program entry point
│   ├── init.c            # Initialization of rules and philosophers
│   ├── actions.c         # Think, eat, sleep, and fork-taking logic
│   ├── routine.c         # Philosopher thread routine and action dispatcher
│   ├── monitor.c         # Monitor thread — checks for death and meal limits
│   ├── start_thread.c    # Thread creation, joining, and cleanup
│   ├── mutex_utils.c     # Mutex initialization, destruction, and thread failure handling
│   ├── time.c            # Millisecond timer, precise sleep, and death flag helpers
│   └── utils.c           # ft_atoi, ft_isdigit, free_rules, and philo_action
└── Makefile
```

## How It Works

Each philosopher runs as an independent thread and cycles through three states: **think → eat → sleep**. A separate monitor thread runs concurrently and checks, every millisecond, whether any philosopher has exceeded `time_to_die` since their last meal, or whether all philosophers have eaten the required number of times.

### Philosopher routine

```
think → take forks → eat → release forks → sleep → repeat
```

Even-numbered philosophers start with a small delay equal to `time_to_eat` to avoid all philosophers competing for forks simultaneously, which eliminates the most common source of deadlock.

For a single philosopher, a special case handles the fact that they can only ever pick up one fork and will inevitably die — the thread locks the fork, prints the action, and waits until `time_to_die` elapses.

### Fork ordering to prevent deadlock

When a philosopher tries to take two forks, they always lock the mutex with the lower memory address first, regardless of whether it's their left or right fork. This consistent ordering prevents the circular wait condition that causes deadlocks.

### Monitor thread

The monitor runs in its own thread and loops continuously until the simulation ends. On each iteration it checks:

- **Death check** — if `get_time_ms() - last_meal_time > time_to_die` for any philosopher, it sets `someone_died`, prints the death message, and exits.
- **Meal check** — if `max_eats` was provided and every philosopher has reached it, it sets `someone_died` to stop all threads cleanly.

### Precise sleep

Standard `usleep` is not accurate enough for the timing requirements of this project. `precise_usleep` loops continuously, checking the elapsed time and sleeping in decreasing intervals (5ms → 0.5ms → 0.1ms) as it approaches the target, combining accuracy with reasonable CPU usage.

## Data Structures

```c
typedef struct s_rules
{
    unsigned long   time_to_die;
    unsigned long   time_to_eat;
    unsigned long   time_to_sleep;
    unsigned long   start_time;
    int             philo;
    int             max_eats;
    int             someone_died;
    pthread_mutex_t *forks;       // one mutex per fork
    pthread_mutex_t print_mutex;  // prevents interleaved output
    pthread_mutex_t meal_mutex;   // protects last_meal_time and meals_eaten
    pthread_mutex_t death_mutex;  // protects someone_died flag
}   t_rules;

typedef struct s_philo
{
    int             id_philo;
    int             meals_eaten;
    unsigned long   last_meal_time;
    t_rules         *rules;
    pthread_mutex_t *left_fork;
    pthread_mutex_t *right_fork;
    pthread_t       thread;
}   t_philo;
```

## Mutexes

| Mutex | Purpose |
|-------|---------|
| `forks[i]` | One per fork — prevents two philosophers from holding the same fork |
| `print_mutex` | Ensures log lines are never interleaved |
| `meal_mutex` | Protects `last_meal_time` and `meals_eaten` from race conditions |
| `death_mutex` | Protects the `someone_died` flag read/written by multiple threads |

## Usage

```bash
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [max_meals]
```

| Argument | Description |
|----------|-------------|
| `number_of_philosophers` | Number of philosophers (and forks), between 1 and 200 |
| `time_to_die` | Milliseconds a philosopher can go without eating before dying |
| `time_to_eat` | Milliseconds it takes to eat |
| `time_to_sleep` | Milliseconds it takes to sleep |
| `max_meals` | Optional — simulation stops when every philosopher has eaten this many times |

### Examples

```bash
./philo 5 800 200 200
./philo 5 800 200 200 7
./philo 1 800 200 200    # single philosopher — will always die
./philo 4 410 200 200    # no philosopher should die
```

## Instructions

### Compile

```bash
make
```

### Clean

```bash
make clean    # removes object files
make fclean   # removes object files and binary
make re       # full rebuild
```

## Resources

- [Dining Philosophers Problem — Wikipedia](https://en.wikipedia.org/wiki/Dining_philosophers_problem)
- [POSIX Threads — pthread documentation](https://man7.org/linux/man-pages/man7/pthreads.7.html)
- [Mutex and race conditions explained](https://www.geeksforgeeks.org/mutex-lock-for-linux-thread-synchronization/)
- [philosophers — 42 project guide](https://harm-smits.github.io/42docs/projects/philosophers)

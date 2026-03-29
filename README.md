# Concurrency Assignment Solutions

## 1) Thread-safe maps

- `problem1/sync_map/main.go` - solution using `sync.Map`
- `problem1/rwmutex_map/main.go` - solution using `map` + `sync.RWMutex`

## 2) Concurrent Counter

- `problem2/legacy_race/main.go` - legacy unsafe version with data race
- `problem2/fix_mutex/main.go` - fixed version using `sync.Mutex`
- `problem2/fix_atomic/main.go` - fixed version using `sync/atomic`

One-sentence explanation:
`counter++` is a non-atomic read-modify-write operation, so concurrent goroutines overwrite each other's updates and produce lost increments.

## 3) Fan-In pattern

- `problem3/fanin/main.go` - `FanIn(ctx, ...<-chan string)` with `sync.WaitGroup` and context cancellation support.

## Quick run

```bash
go run -race ./problem1/sync_map
go run -race ./problem1/rwmutex_map

go run ./problem2/legacy_race
go run -race ./problem2/legacy_race

go run -race ./problem2/fix_mutex
go run -race ./problem2/fix_atomic

go run -race ./problem3/fanin
```


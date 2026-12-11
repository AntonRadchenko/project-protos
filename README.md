# project-protos

Общие proto-контракты для микросервисов [users-service](https://github.com/AntonRadchenko/users-service) и [tasks-service](https://github.com/AntonRadchenko/tasks-service). Здесь лежат схемы gRPC и сгенерированный по ним Go-код, поэтому оба сервиса используют одни и те же типы и методы.

## Что внутри
- `proto/user`: сервис `UserService` (создание, получение, список, обновление и удаление пользователей)
- `proto/task`: сервис `TaskService` (то же самое для задач, плюс список задач пользователя)
- файлы `*.pb.go` и `*_grpc.pb.go` сгенерированы из `.proto`, руками их не правят

## Как подключить в сервис
`go get github.com/AntonRadchenko/project-protos@v1.0.4`

Версии выпускаются тегами (сейчас v1.0.4), так что сервисы сами решают, когда обновляться.

## Как пересобрать код после изменения схемы
Нужны `protoc`, `protoc-gen-go` и `protoc-gen-go-grpc`. Дальше:

`make generate` генерирует Go-код из `.proto`, `make clean` удаляет сгенерированные файлы.

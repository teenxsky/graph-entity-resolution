.PHONY: help
help:
	@echo "\033[33mДоступные команды:\033[0m"
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-30s\033[0m %s\n", $$1, $$2}'

.PHONY: build
build: ## Собрать Thesis PDF
	@tectonic -X build

.PHONY: build-check
build-check: ## Проверка сборки проекта
	@tectonic -X build --keep-logs

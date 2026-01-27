GREEN  := \033[0;32m
YELLOW := \033[0;33m
RESET  := \033[0m

all: sudo-true install-homebrew install-git install-go install-docker install-starship

sudo-true:
	@sudo true

install-homebrew:
	@echo "${YELLOW}\nInstalling Brew...\n${RESET}"
	@curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh | sudo -u $$USER /bin/bash
	@echo "${GREEN}Installed Brew successfully!${RESET}"

install-git:
	@echo "${YELLOW}\nInstalling Git...\n${RESET}"
	brew install git
	@echo "${GREEN}\nInstalled Git successfully!${RESET}"

install-go:
	@echo "${YELLOW}\nInstalling Golang...\n${RESET}"
	brew install go
	@echo "${GREEN}\nInstalled Golang successfully!${RESET}"

install-docker:
	@echo "${YELLOW}\nInstalling Docker...\n${RESET}"
	brew install --cask docker
	@echo "${GREEN}\nInstalled Docker successfully!${RESET}"

install-starship:
	@echo "${YELLOW}\nInstalling Starship...\n${RESET}"
	brew install starship && echo
	echo >> ~/.zshrc && cat starship_cfg.txt >> ~/.zshrc
	cp -r starship.toml ~/.config
	@echo "${GREEN}\nInstalled Starship successfully!${RESET}"

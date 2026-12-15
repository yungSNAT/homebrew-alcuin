# homebrew-alcuin

[![Homebrew](https://github.com/yungSNAT/homebrew-alcuin/actions/workflows/homebrew.yml/badge.svg?branch=main)](https://github.com/yungSNAT/homebrew-alcuin/actions/workflows/homebrew.yml) [![Codecov](https://codecov.io/gh/yungSNAT/homebrew-alcuin/branch/main/graph/badge.svg)](https://app.codecov.io/gh/yungSNAT/homebrew-alcuin) [![licence: Apache-2.0](.github/assets/badges/licence.svg)](LICENSE)

> [!WARNING]
> **Archived (15 December 2026):** [yungSNAT/Alcuin](https://github.com/yungSNAT/Alcuin) is archived because OpenAI now shares one usage allowance across ChatGPT higher-reasoning models and Codex ([Understanding ChatGPT and Codex shared usage limits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits)). This tap is archived alongside it and no longer maintained.

Install the [Alcuin](https://github.com/yungSNAT/Alcuin) command-line tool and MCP server with Homebrew on Apple silicon Macs or on Linux with an Arm64 or x86-64 processor.

## Install

```sh
brew install yungSNAT/alcuin/alcuin
alcuin --version
brew test yungSNAT/alcuin/alcuin
```

The [Homebrew workflow](.github/workflows/homebrew.yml) installs and tests Alcuin on macOS and Linux. It checks each supported release archive against its platform and checksum. Codecov measures the Ruby formula in this tap.

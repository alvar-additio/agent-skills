# Agent Skills

Collection of Agent Skills. Currently ships one skill: [`mui-v9-migrate`](./skills/mui-v9-migrate).

## Install

```bash
npx skills add <owner>/agent-skills --skill mui-v9-migrate
```

Replace `<owner>` with the GitHub user/org hosting this repo.

## Skills

| Skill                                       | Description                                     |
| ------------------------------------------- | ----------------------------------------------- |
| [`mui-v9-migrate`](./skills/mui-v9-migrate) | Upgrade a Material UI v7 (or v6) project to v9. |

## Develop

Requires [Bun](https://bun.sh) `>=1.1`.

```bash
bun install
bun run lint
bun run format
```

## License

MIT

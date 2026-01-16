# ts-repair Skill

Agent skill for [ts-repair](https://github.com/ts-repair/ts-repair), an oracle-guided TypeScript repair engine.

## What is ts-repair?

ts-repair turns TypeScript compiler diagnostics into **verified repair plans**. Instead of giving agents raw errors and hoping they fix them, ts-repair:

1. Speculatively applies every candidate fix
2. Re-runs the type checker
3. Only surfaces fixes that provably reduce errors

Agents receive a verified repair plan with ordered steps, not guesswork.

## Using as a Skill

Add to your Claude Code configuration:

```json
{
  "skills": ["github:ts-repair/skill"]
}
```

## Documentation

| File | Description |
|------|-------------|
| [SKILL.md](SKILL.md) | Skill entry point and quick reference |

More documentation will be added as ts-repair is developed.

## Links

- [ts-repair Repository](https://github.com/ts-repair/ts-repair) — The repair engine
- [Website](https://ts-repair.ai) — Project homepage

## License

MIT License

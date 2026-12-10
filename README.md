# pr-evidence

Skill de Claude Code que genera la evidencia verificable de que un cambio funciona
(colección de Postman, ejecución, capturas, archivos generados) antes de abrir un PR
en los repos de UNI2-Microcredito.

La definición completa está en [`SKILL.md`](SKILL.md).

## Instalación

```bash
git clone https://github.com/UNI2-Microcredito/pr-evidence.git ~/.claude/skills/pr-evidence
```

Para actualizar:

```bash
git -C ~/.claude/skills/pr-evidence pull
```

## Uso

Claude la usa sola antes de `gh pr create`, o la invocas con `/pr-evidence`
(también con frases como "listo para PR" o "adjuntar evidencia").

## Estado

- Backend (API): definido.
- Frontend (Playwright): pendiente de definir.

Cambios a la skill: abrir PR contra `main`.

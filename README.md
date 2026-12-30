# Frame

A semantic UI design system you steer in plain language.

Describe a change such as "make this feel calmer" or "add an audit trail", and Frame turns it into changes to design tokens or to the screen layout, then shows the result. It never edits raw CSS: changes are made in a fixed vocabulary of tokens like surface, border, radius, density and motion.

## How it works

- **Domains** describe a product area, with its tone, density, personas and rules. Examples are seeded into the database.
- **Rules** apply in layers. From strongest to weakest: override, state, component, context, persona, project, theme, base.
- **The interpreter** is an AI agent that returns token or layout changes in a fixed format. See `app/Ai/Agents/ConstraintInterpreter.php`.
- **The resolver** combines the layers into final values. See `resources/js/lib/frame/`.

## Setup

Requires PHP 8.4 or newer, Composer and Node.js.

```sh
composer setup
php artisan db:seed --class=DomainSeeder
composer dev
```

Set `OPENAI_API_KEY` in `.env` to use the interpreter. `FRAME_AI_MODEL` chooses the model.

## Tests

```sh
composer test
```

Built with Laravel, Inertia, React and Tailwind CSS.

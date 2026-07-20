# ✓ Bean Validation Playground — `@Valid` constraints → live Spring 400 field errors

An interactive, single-file model of **Jakarta Bean Validation** and Spring's `@Valid` request handling that runs entirely in your browser — no backend, no build step.

**▶ Live:** https://dev48v.github.io/bean-validation/

Most people learn Bean Validation by memorizing which annotation does what and then getting surprised by the error JSON. This shows both at once: edit a request DTO and watch each constraint flip pass/fail, with the exact `MethodArgumentNotValidException` 400 body Spring returns updating live.

## What it shows

- **The constraints, live** — `@NotBlank`, `@NotNull`, `@Size(min,max)`, `@Email`, `@Min`, `@Max`, `@Pattern(regexp)`. Each annotation on each field lights up green (passes) or red (fails) as you type, using the real Hibernate Validator default messages.
- **Multiple constraints per field** — `password` carries `@NotBlank @Size @Pattern` at once; each violation is reported independently, exactly like the real validator.
- **Nested `@Valid` cascade** — the `address` object is only validated because the field is annotated `@Valid`. This is the single most common "why isn't my nested validation running?" bug — remove `@Valid` in real code and Spring skips the whole object.
- **The 400 response** — a faithful `MethodArgumentNotValidException` body: `timestamp`, `status`, `error`, a `message` with the error count, and an `errors[]` array of `{ field, rejectedValue, message }`, plus `path`.

## Try it

1. **fill valid** → all green, `200 OK` with the created resource.
2. **break it** → every field fails; the response becomes a `400 Bad Request` with one entry per violated constraint. Fix fields one at a time and watch the error list shrink.
3. Type into any field and watch its constraint chips and inline error update instantly.

Constraint semantics, cascade rules, and the 400 body shape match the real thing; it runs offline.

## Run locally

It's one file. Open `index.html`, or:

```bash
python -m http.server 8000   # then visit http://localhost:8000
```

## License

MIT © 2026 [dev48v](https://github.com/dev48v) — [dev48v.infy.uk](https://dev48v.infy.uk)

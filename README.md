# Ferra SMTP

A minimal send-mail client for [Ferra](https://github.com/ferra-lang/ferra).

Ferra SMTP runs the plain SMTP dialogue (EHLO, MAIL FROM, RCPT TO, DATA, QUIT) over `std::net::TcpStream` and exposes the small helpers it is built from.

## Features

- One-call sending with `send_mail`.
- Message building with `From`, `To`, and `Subject` headers and the terminating `.` line.
- Reply code parsing and final-reply detection.
- No external dependencies.

## Install

```sh
ferra add smtp
```

Packages are published through the [Ferra registry](https://github.com/ferra-lang/registry).

## Quick start

```ferra
fn main() {
    match smtp::send_mail("127.0.0.1:25", "localhost", "a@x", "b@y", "Hi", "body") {
        Ok(_) => println!("sent"),
        Err(e) => println!("smtp error: {}", e),
    }
}
```

Build a message without sending it:

```ferra
let msg = smtp::build_message("a@x", "b@y", "Hi", "body");
// "From: a@x\r\nTo: b@y\r\nSubject: Hi\r\n\r\nbody\r\n.\r\n"
```

## API overview

| Function | Description |
| --- | --- |
| `send_mail(addr, helo, from, to, subject, body) -> Result<(), String>` | Connect to `addr` and send one message |
| `build_message(from, to, subject, body) -> String` | Headers, body, and the `.` terminator |
| `reply_code(line) -> i32` | Three-digit reply code, or `-1` for short lines |
| `is_final_reply(line) -> bool` | True for `250 OK`, false for continuation lines like `250-OK` |

## Build and test

```sh
ferra build
ferra test
```

Run the example:

```sh
cd examples/demo
ferra run
```

## Current scope

- Plain SMTP only: no TLS/STARTTLS and no authentication.
- One recipient per call.
- Each reply is taken from a single read of up to 4096 bytes; multi-line replies are not reassembled.
- The body is sent as-is: no dot-stuffing and no line-ending normalisation.
- Tested with unit fixtures only. No live SMTP server was available on the build host, so the dialogue has not been run end-to-end.

## License

See [LICENSE](LICENSE).

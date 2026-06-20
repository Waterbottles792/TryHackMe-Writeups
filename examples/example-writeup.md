# Example: Simple Room

Room name — https://tryhackme.com/room/example

## Date

2026-06-20

## Author

vkram

## Summary

This example demonstrates the writeup format.

## Tools

- nmap
- curl

## Steps

1. Enumeration

```sh
nmap -sC -sV -oN nmap.txt 10.10.10.10
```

2. Initial foothold

- Found a web page with an upload endpoint.

3. Privilege escalation

- Checked for SUID binaries.

## Commands

See the `nmap` command above.

## Screenshots

None for this example.

## Notes

This is a minimal example to show structure.

## Conclusion

Use `WRITEUP_TEMPLATE.md` for new writeups.

# Security

## Supported Set-ups with the Alix projects
L4 - TCP-level

L7 - Application-level

| Set-Up | AntiBot          | ClockSkew | FireWall | AntiDDoS (Detection) |
| ------- | ------------------ | ------ | ----- | ----- |
| AlixVelocity   | :white_check_mark: | :x: | L7 | L7 |
| AlixSystem   | :white_check_mark:                | :x: | L7 |L7 |
| AlixVelocity (+AlixAtaraxia)   | :white_check_mark:  | :white_check_mark:  | L4 |L7 |
| AlixSystem (+AlixAtaraxia)   | :white_check_mark:  | :white_check_mark:  | L4 |L7 |
| AlixSystem (Backend behind a proxy)   | :x: | :x: | N/A | N/A |

Bear in mind, that Alix currently does not yet guard against L4 DDoS attacks. If the L7 attack does not include enough information, Alix's responses are also currently limited to rate limiting and Panic Mode, until stabilized, to prevent false firewalls.

## Reporting a Vulnerability

If you have found a serious vulnerability in Alix, you can report it to me directly via
private message on discord at `_shadowofheaven_` or on the [Alix Development Discord Server](https://discord.com/invite/bWjmA7s3xV).
You can additionally report it here on github in the `Security and quality` tab.
I will try my best to come up with a patch in a timely manner. Suggestions for the fix are welcome alongside the report

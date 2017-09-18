**Vulnerable filter: [lax_domain_name.php](https://github.com/stasinopoulos/commix-testbed/blob/master/scenarios/filters/lax_domain_name.php)**

`python commix.py --url="http://192.168.2.11/commix-testbed/scenarios/filters/lax_domain_name.php" --data="addr=123" --prefix="a.b.c" --suffix="d.e.f"`

**Vulnerable filter: [no_space.php](https://github.com/stasinopoulos/commix-testbed/blob/master/scenarios/filters/no_space.php)**

`python commix.py --url="http://192.168.2.11/commix-testbed/scenarios/filters/no_space.php" --data="addr=123" --tamper="space2ifs"`

**Vulnerable filter: [no_space_no_colon_no_pipe_no_ampersand.php](https://github.com/stasinopoulos/commix-testbed/blob/master/scenarios/filters/no_space_no_colon_no_pipe_no_ampersand.php)**

`python commix.py --url="http://192.168.2.11/commix-testbed/scenarios/filters/no_space_no_colon_no_pipe_no_ampersand.php" --data="addr=123" --tamper="space2ifs"`

**Vulnerable filter: [no_space_no_colon_no_pipe_no_ampersand_no_dollar.php](https://github.com/stasinopoulos/commix-testbed/blob/master/scenarios/filters/no_space_no_colon_no_pipe_no_ampersand_no_dollar.php)**

`python commix.py --url="http://192.168.2.11/commix-testbed/scenarios/filters/no_space_no_colon_no_pipe_no_ampersand_no_dollar.php" --data="addr=123" --tamper="space2htab"`

**Vulnerable filter: [no_colon_no_pipe_no_ampersand_no_dollar.php](https://github.com/stasinopoulos/commix-testbed/blob/master/scenarios/filters/no_colon_no_pipe_no_ampersand_no_dollar.php)**

`python commix.py --url="http://192.168.2.11/commix-testbed/scenarios/filters/no_colon_no_pipe_no_ampersand_no_dollar.php" --data="addr=123"`

**Vulnerable filter: [no_white_chars.php](https://github.com/stasinopoulos/commix-testbed/blob/master/scenarios/filters/no_white_chars.php)**

`python commix.py --url="http://192.168.2.11/commix-testbed/scenarios/filters/no_white_chars.php" --data="addr=123" --tamper="space2ifs"`

**Vulnerable filter: [no_white_chars_start_alphanum.php](https://github.com/stasinopoulos/commix-testbed/blob/master/scenarios/filters/no_white_chars_start_alphanum.php)**

`python commix.py --url="http://192.168.2.11/commix-testbed/scenarios/filters/no_white_chars_start_alphanum.php" --data="addr=123" --tamper="space2ifs" --prefix="abc"`

**Vulnerable filter: [no_white_chars_stop_alnum.php](https://github.com/stasinopoulos/commix-testbed/blob/master/scenarios/filters/no_white_chars_stop_alnum.php)**

`python commix.py --url="http://192.168.2.11/commix-testbed/scenarios/filters/no_white_chars_stop_alnum.php" --data="addr=123" --tamper="space2ifs"`

**Vulnerable filter: [simple_stop_alphanum.php](https://github.com/stasinopoulos/commix-testbed/blob/master/scenarios/filters/simple_stop_alphanum.php)**

`python commix.py --url="http://192.168.2.11/commix-testbed/scenarios/filters/simple_stop_alphanum.php" --data="addr=123" --prefix="abc"`

**Vulnerable filter: [simple_start_alphanum.php](https://github.com/stasinopoulos/commix-testbed/blob/master/scenarios/filters/simple_start_alphanum.php)**

`python commix.py --url="http://192.168.2.11/commix-testbed/scenarios/filters/simple_start_alphanum.php" --data="addr=123"`
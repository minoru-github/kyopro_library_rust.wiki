```
type Map = Vec<Vec<usize>>;

#[derive(Debug, Clone)]
struct Input {
    n: usize,
    kinds: usize,
    map: Map,
}

impl Input {
    fn read() -> Self {
        let result = match std::env::args().len() {
            1 => {
                let input = Self::read_console();
                Ok(input)
            }
            2 => {
                let args: Vec<String> = std::env::args().collect();
                let input_path = &args[1];
                let input = Self::read_file(&input_path);
                Ok(input)
            }
            _ => {
                eprintln!("Illegal args");
                Err("Illegal args.")
            },
        };
        
        return result.expect("illegal input");
    }

    fn read_console() -> Input {
        // a : 型
        // (a,b) : (型, 型)
        // a_vec : [型;サイズ]
        // a_vec2 : [[型;サイズ];サイズ]
        // S : [chars; n] or Chars
        input! {
            (n, kinds) : (usize, usize),
            map : [String; n],
        };

        let map = Self::split_ahc013input(&map);

        return Input { n, kinds, map };
    }

    fn read_file(path: &String) -> Input {
        let mut fs = File::open(path).expect("input file can't open");
        let mut string = String::new();
        fs.read_to_string(&mut string)
            .expect("can't read to string");

        let input = Self::parse_ahc013input(&string);

        return input;
    }

    fn debug(result: &Result<Input, &str>) {
        println!("{:?}", result);
    }

    // for ahc013
    fn split_ahc013input(map: &Vec<String>) -> Map {
        let mut splitted = Vec::new();
        for row in map {
            let mut kind_vec = Vec::new();
            row.chars().collect::<Vec<char>>().iter().for_each(|kind| {
                let kind = (*kind).to_digit(10).unwrap() as usize;
                kind_vec.push(kind);
            });
            splitted.push(kind_vec);
        }
        splitted
    }

    // for ahc013
    fn parse_ahc013input(string: &String) -> Input {
        let mut lines = string.lines();

        let mut nk = lines.next().unwrap().split_whitespace();
        let n = nk.next().unwrap().parse::<usize>().unwrap();
        let kinds = nk.next().unwrap().parse::<usize>().unwrap();

        let mut map: Map = Vec::new();
        for line in lines {
            let mut usize_vec: Vec<usize> = Vec::new();
            let char_vec: Vec<char> = line.chars().collect();
            for c in char_vec {
                let value = c.to_digit(10).unwrap() as usize;
                usize_vec.push(value);
            }
            map.push(usize_vec);
        }

        return Input { n, kinds, map };
    }
}

```
[CCF recent list](https://github.com/JackieTseng/conference_call_for_paper)

[transformer](https://jalammar.github.io/illustrated-transformer/)

---
Code record
``` python
    with open(bio_url, 'r', encoding='utf-8') as bio_file:
        x = list()
        y = list()
        line = bio_file.readline()
        n_layers = line.count('\t')
        columns = [[value] for value in line.split()]
        for line in bio_file:
            if line != '\n':
                line_values = line.split()
                for i in range(n_layers):
                    columns[i].append(line_values[i])

            else:  # end of a sentence
                x.append([sorted_idx[bisect_left(vocab, word)] for word in columns[0]])
                length = len(columns[0])
                if length > max_len:
                    max_len = length
                records = infer_records(columns[1:])
```
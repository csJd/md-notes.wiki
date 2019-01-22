[CCF recent list](https://github.com/JackieTseng/conference_call_for_paper)

[transformer](https://jalammar.github.io/illustrated-transformer/)

---
Code record
``` python
    with open(data_url, 'r', encoding='utf-8') as bio_file:
        first_line = bio_file.readline()
        n_columns = first_line.count('\t')
        columns = [[x] for x in first_line.split()]
        for line in bio_file:
            if line != '\n':
                line_values = line.split()
                for i in range(n_columns):
                    columns[i].append(line_values[i])

            else:  # end of a sentence
                sentence = columns[0]
                x.append([sorted_idx[bisect_left(vocab, word)] for word in sentence])
                length = len(sentence)
                if length > max_len:
                    max_len = length
                y.append(infer_records(columns[1:]))
                columns = [list() for i in range(n_columns)]
    joblib.dump((x, y), save_url)
    return x, y
```
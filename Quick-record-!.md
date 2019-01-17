[CCF recent list](https://github.com/JackieTseng/conference_call_for_paper)

[transformer](https://jalammar.github.io/illustrated-transformer/)

---
Code record
``` python
        regions = list()
        for left in range(0, self.max_len):
            for right in range(left + 1, self.max_len):
                if right - left + 1 >= self.max_region:
                    regions.append(torch.cat([out[left], torch.mean(out[left:right], dim=0), out[right - 1]], dim=-1))
                    # shape of each region: (batch_size, 3 * n_hidden)
        output = torch.stack([self.region_clf(region) for region in regions], dim=0)
```
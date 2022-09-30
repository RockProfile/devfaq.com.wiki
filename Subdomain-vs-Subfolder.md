An initial decision has to be made as to wether devfaq.com should utilise a submdomain vs subfolders such as:

| Site   | Proposed Subdomain URL     | Proposed subfolder URL    |
| ------ | -------------------------- | ------------------------- |
| php    | https://php.devfaq.com     | https://devfaq.com/php    |
| python | https://python.devfaq.com  | https://devfaq.com/python |
| sqlite | https://sqlite.devfaq.com  | https://devfaq.com/sqlite |

## Subdomains Pros and Cons

| Pros                                                         | Cons                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| Greater segragation between namespaces                       | Overhead for setup                                           |
| Each site could have an independant look and feel without compromising the overall look and feel | Potentially reduced findability |
|                                                              | Harder development as would require facility for subdomains  |
  
## Subfolders Pros and Cons

| Pros                                                         | Cons                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| Simple setup                                                 | No clear distinction between sites                           |
| Increased findability as everything could be linked as part of the main site | Design of site would need to stay consistant removing ability to customise |
| Easier development                                           |                                                              |

## Conclusion

At present the decision has been made to use subdomains, although this creates a more difficult development environment, it improves the 
flexibility of the site. The more difficuly development should not compromise the final product.
```javascript
module.exports = {
    name: 'command',
    description: 'lorem ipsum',
    usage: '`command [arg1] [arg2]`',
    arguments: `\`arg1\`: lorem
\`arg2\`: ipsum
    `,

    execute(message, words) {
        // command script goes here
    }
};
```
Put command files in the commands/ folder. The name of the file should match its `name` attribute.

In the basic help message, this command would look like this:  

**`command`**  
lorem ipsum  

In the command's help message, this command would look like this:

**`command`**  
lorem ipsum  
**Usage**  
`command [arg1] [arg2]`  
**Arguments**  
`arg1`: lorem  
`arg2`: ipsum  

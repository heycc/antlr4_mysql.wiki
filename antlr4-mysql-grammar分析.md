## 编译parser
```shell
alias antlr4='java -Xmx500M -cp "/usr/local/lib/antlr-4.7.1-complete.jar:$CLASSPATH" org.antlr.v4.Tool'
antlr4  -Dlanguage=Python2 MySqlParser.g4
```
## tree walker 遍历解析过程
```python
#!/bin/env python
# -*- coding: utf8 -*-

from antlr4 import *
from MySqlLexer import MySqlLexer
from MySqlParser import MySqlParser
from MySqlParserListener import MySqlParserListener
import sys

class CustomListener(MySqlParserListener):
    def enterRoot(self, ctx):
        print "root", ctx.getText()
    def enterSqlStatements(self, ctx):
        print "sqls", ctx.getText()
    def enterSqlStatement(self, ctx):
        print "sql", ctx.getText(), type(ctx)
        for child in ctx.getChildren():
            if isinstance(child, MySqlParser.DmlStatementContext):
                print "dml", child
                self.printContent(child, 0)
        # print ctx.getChild(0).getText()
    def _enterFromClause(self, ctx):
        print ctx.getText()

    def printContent(self, ctx, i):
        print "print context: %s"%i, type(ctx), ctx.getText()
        if isinstance(ctx, tree.Tree.TerminalNodeImpl):
            return
        for child in ctx.getChildren():
            self.printContent(child, i+1)

def main():
    lexer = MySqlLexer(FileStream(sys.argv[1]))
    stream = CommonTokenStream(lexer)
    parser = MySqlParser(stream)
    tree = parser.root()
    printer = CustomListener()
    walker = ParseTreeWalker()
    walker.walk(printer, tree)

if __name__ == '__main__':
    main()
```

## 分析过程
**大小写问题**

输入sql
```
select a from tb_test where name = "abc";
```
解析报错
```
[root@localhost antlr]# python main.py test.sql
line 1:16 mismatched input '_' expecting {<EOF>, 'ALTER', 'ANALYZE', 'CALL', 'CHANGE', 'CHECK', 'CREATE', 'DELETE', 'DESC', 'DESCRIBE', 'DROP', 'EXPLAIN', 'GRANT', 'INSERT', 'KILL', 'LOAD', 'LOCK', 'OPTIMIZE', 'PURGE', 'RELEASE', 'RENAME', 'REPLACE', 'REVOKE', 'SELECT', 'SET', 'SHOW', 'UNLOCK', 'UPDATE', 'USE', 'BEGIN', 'BINLOG', 'CACHE', 'CHECKSUM', 'COMMIT', 'DEALLOCATE', 'DO', 'FLUSH', 'HANDLER', 'HELP', 'INSTALL', 'PREPARE', 'REPAIR', 'RESET', 'ROLLBACK', 'SAVEPOINT', 'START', 'STOP', 'TRUNCATE', 'UNINSTALL', 'XA', 'EXECUTE', 'SHUTDOWN', '--', '(', ';'}
root _="abc";
```
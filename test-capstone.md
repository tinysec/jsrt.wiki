```javascript
const printf = require("cprintf").printf;
const capstone = require("capstone");


function main(  )
{
	var hCapstone = capstone.open( "CS_ARCH_X86" , "CS_MODE_32" );
	
	capstone.setOption(hCapstone , "CS_OPT_DETAIL" , "CS_OPT_ON" );
	
	var insts = capstone.disasm( hCapstone , "8BFF" , 0x1000000 );
	
	printf( "%s\t%s %s\n" , insts[0].address , insts[0].mnemonic , insts[0].op_str );
	
	capstone.close( hCapstone );

	return 0;
}

if ( !module.parent )
{
	main();
}
```



# input: TCB_t* or TCB address
define dump_task_backtrace
    save breakpoints ~/tmp_brk_____.rec

    delete
    delete

	## return from vTaskSwitchContext
	b *(OS_Trap_Interrupt_SWI + 92)

    continue

	echo \033[36m
	echo pxCurrentTCB=
	p/x pxCurrentTCB
	echo \033[0m

	set $pTCB_org=pxCurrentTCB
    set pxCurrentTCB=$arg0

	## stop at the last line of OS_Trap_Interrupt_SWI
	b *(OS_Trap_Interrupt_SWI + 152)
	continue

	echo \033[36m
	backtrace
	echo \033[0m

	set $pc=OS_Trap_Interrupt_SWI
	delete
	delete

	## before enter vTaskSwitchContext
	b *(OS_Trap_Interrupt_SWI + 80)
	continue

	set $pc=*(OS_Trap_Interrupt_SWI + 92)
	set pxCurrentTCB=$pTCB_org
	delete
	delete

    source ~/tmp_brk_____.rec
    shell rm -f ~/tmp_brk_____.rec

	echo \033[36m
	echo pxCurrentTCB=
	p/x pxCurrentTCB
	echo \033[0m

	continue

end
 
set prompt \033[31mgdb$ \033[0m
set logging file ~/working/image/gdg.log
# set logging on
# set logging redirect off
# set logging off

define dump_vtable
	# H/w vtable
	echo \nOS_Int_Vectors(OS_Trap_Int_Comm, interrupt start: 9 ~):\n\n
	p/x &OS_Int_Vectors

	# OS vtable
	echo OS_Trap_Int_Comm -> OS_CPU_Vector_Table\n
	echo \nOS_CPU_Vector_Table:\n\n
	p/x OS_CPU_Vector_Table

	# Group02_Vector
    echo \n\nGroup02_Vector_Table(irq= 2, _group02_irq_handler):\n\n
	echo IRQ_G02_SPI_CLK_EN_INT          0\n
	echo IRQ_G02_SDIO_WAKE               1\n
	echo IRQ_G02_I2CMST1                 2\n
	echo IRQ_G02_SPIMST1                 3\n
	echo IRQ_G02_SPIMST2                 4\n
	echo IRQ_G02_SPISLV0                 5\n
	echo IRQ_G02_SPISLV1                 6\n
	echo IRQ_G02_I2STRX1                 7\n
	echo IRQ_G02_BLE_LL0                 23\n
	echo IRQ_G02_BLE_LL1                 24\n
	echo IRQ_G02_BLE_LL2                 25\n
	echo IRQ_G02_BLE_LL3                 26\n
	echo IRQ_G02_BLE_LL4                 27\n
	echo IRQ_G02_UART1_DATA_TX           28\n
	echo IRQ_G02_UART1_DATA_RX           29\n
	echo IRQ_G02_UART1_DATA_RX_TOUT      30\n
	echo IRQ_G02_UART1_DATA_MULTI        31\n\n
	echo Group02_Vector_Table =
	p/x &Group02_Vector_Table
    p/x Group02_Vector_Table

	# Group15_Vector
    echo \n\nGroup15_Vector_Table(irq= 15, _group15_irq_handler):\n\n
	echo IRQ_G15_DMN_NOHIT               0\n
	echo IRQ_G15_ALC_ERR                 1\n
	echo IRQ_G15_RLS_ERR                 2\n
	echo IRQ_G15_ALC_ABT                 3\n
	echo IRQ_G15_ALC_TIMEPUT             8\n
	echo IRQ_G15_REQ_LOCK                9\n
	echo IRQ_G15_TX_LIMIT                10\n
	echo IRQ_G15_ID_THOLD_RX             11\n
	echo IRQ_G15_ID_THOLD_TX             12\n
	echo IRQ_G15_DOUBLE_RLS              13\n
	echo IRQ_G15_RX_ID_LEN_THOLD         14\n
	echo IRQ_G15_TX_ID_LEN_THOLD         15\n
	echo IRQ_G15_ALL_ID_LEN_THOLD        16\n
	echo IRQ_G15_TRASH_CAN               17\n
	echo IRQ_G15_MB_LOWTHOLD             18\n
	echo IRQ_G15_DTIM_TIMER              19\n
	echo IRQ_G15_EDCA0_LOW_THRESHOLD     20\n
	echo IRQ_G15_EDCA1_LOW_THRESHOLD     21\n
	echo IRQ_G15_EDCA2_LOW_THRESHOLD     22\n
	echo IRQ_G15_EDCA3_LOW_THRESHOLD     23\n
	echo IRQ_G15_EDCA_BK                 24\n
	echo IRQ_G15_EDCA_BE                 25\n
	echo IRQ_G15_EDCA_VI                 26\n
	echo IRQ_G15_EDCA_VO                 27\n
	echo IRQ_G15_EDCA_MNT                28\n
	echo IRQ_G15_EDCA_BCN                29\n
	echo IRQ_G15_ECCP                    30\n
	echo IRQ_G15_EARLY_TERMINATE         31\n\n
	echo Group15_Vector_Table =
	p/x &Group15_Vector_Table
    p/x Group15_Vector_Table

	# Group31_Vector
    echo \n\nGroup31_Vector_Table(irq= 31, _group31_irq_handler):\n\n
	echo IRQ_G31_WIFI_PHY           23\n
	echo IRQ_G31_UART_DBG_TX        24\n
	echo IRQ_G31_UART_DBG_RX        25\n
	echo IRQ_G31_UART_RX_TOUT       26\n
	echo IRQ_G31_UART_DBG_MULTI     27\n
	echo IRQ_G31_UART_DATA_TX       28\n
	echo IRQ_G31_UART_DATA_RX       29\n
	echo IRQ_G31_UART_DATA_RX_TOUT  30\n
	echo IRQ_G31_UART_DATA_MULTI    31\n\n
	echo Group31_Vector_Table
	p/x &Group31_Vector_Table
    p/x Group31_Vector_Table
end

define dump_soc_reg_base
	# H/w register base
    echo HW_SYS_REG             ((HW_SYS_REG_Type*)           0xC0000000)\n
    echo HW_CSR_ALLON           ((HW_CSR_ALLON_Type*)         0xC0000100)\n
    echo HW_TU0_US_REG          ((HW_TU0_US_REG_Type*)        0xC0000200)\n
    echo HW_TU1_US_REG          ((HW_TU0_US_REG_Type*)        0xC0000210)\n
    echo HW_TU2_US_REG          ((HW_TU0_US_REG_Type*)        0xC0000220)\n
    echo HW_TU3_US_REG          ((HW_TU0_US_REG_Type*)        0xC0000230)\n
    echo HW_TM0_MS_REG          ((HW_TU0_US_REG_Type*)        0xC0000240)\n
    echo HW_TM1_MS_REG          ((HW_TU0_US_REG_Type*)        0xC0000250)\n
    echo HW_TM2_MS_REG          ((HW_TU0_US_REG_Type*)        0xC0000260)\n
    echo HW_TM3_MS_REG          ((HW_TU0_US_REG_Type*)        0xC0000270)\n
    echo HW_MCU_WDT_REG         ((HW_MCU_WDT_REG_Type*)       0xC0000280)\n
    echo HW_SYS_WDT_REG         ((HW_SYS_WDT_REG_Type*)       0xC0000284)\n
    echo HW_PWM_REG             ((HW_PWM_REG_Type*)           0xC0000300)\n
    echo HW_TAS_REG             ((HW_TAS_REG_Type*)           0xC0000400)\n
    echo HW_IO_REG              ((HW_IO_REG_Type*)            0xC0000500)\n
    echo HW_CSR_I2C_SLV         ((HW_CSR_I2C_SLV_Type*)       0xC0000600)\n
    echo HW_IO_REG1             ((HW_IO_REG1_Type*)           0xC0000700)\n
    echo HW_SD_REG              ((HW_SD_REG_Type*)            0xC0000800)\n
    echo HW_SPI_REG             ((HW_SPI_REG_Type*)           0xC0000A00)\n
    echo HW_UART_REG            ((HW_UART_REG_Type*)          0xC0000C00)\n
    echo HW_DAT_UART1_REG       ((HW_DAT_UART_REG_Type*)      0xC0000D00)\n
    echo HW_DAT_UART2_REG       ((HW_DAT_UART_REG_Type*)      0xC0000E00)\n
    echo HW_ADC_REG             ((HW_ADC_REG_Type*)           0xC0000F00)\n
    echo HW_FLASH_SPI_REG       ((HW_FLASH_SPI_REG_Type*)     0xC0001000)\n
    echo HW_INT_CTRL_REG        ((HW_INT_CTRL_REG_Type*)      0xC0002000)\n
    echo HW_SYS_UTILS           ((HW_SYS_UTILS_Type*)         0xC0003000)\n
    echo HW_RTC_MISC_REG        ((HW_RTC_MISC_REG_Type*)      0xC0004000)\n
    echo HW_PDM_REG             ((HW_PDM_REG_Type*)           0xC0005000)\n
    echo HW_CSR_CTMR_REG        ((HW_CSR_CTMR_REG_Type*)      0xC0005100)\n
    echo HW_HCI_REG             ((HW_HCI_REG_Type*)           0xC1000000)\n
    echo HW_CO_REG              ((HW_CO_REG_Type*)            0xC2000000)\n
    echo HW_EFS_REG             ((HW_EFS_REG_Type*)           0xC2000100)\n
    echo HW_MRX_REG             ((HW_MRX_REG_Type*)           0xC6000000)\n
    echo HW_AMPDU_REG           ((HW_AMPDU_REG_Type*)         0xC6001000)\n
    echo HW_MAC_DTIMC_REG       ((HW_MAC_DTIMC_REG_Type*)     0xCA001000)\n
    echo HW_APP_SECURITY_REG    ((HW_APP_SECURITY_REG_Type*)  0xCA100000)\n
    echo HW_CSR_TU_PMU          ((HW_CSR_TU_PMU_Type*)        0xCCB0B000)\n
    echo HW_I2S0_REG            ((HW_I2S0_REG_Type*)          0xD0001000)\n
    echo HW_I2S1_REG            ((HW_I2S0_REG_Type*)          0xD0001400)\n
    echo HW_I2C0_REG            ((HW_I2C0_REG_Type*)          0xD0003000)\n
    echo HW_I2C1_REG            ((HW_I2C0_REG_Type*)          0xD0003400)\n
    echo HW_SPIMST_REG          ((HW_SPIMST_REG_Type*)        0xD0005000)\n
    echo HW_SPIMST1_REG         ((HW_SPIMST_REG_Type*)        0xD0005400)\n
    echo HW_SPIMST2_REG         ((HW_SPIMST_REG_Type*)        0xD0005800)\n
    echo HW_SPI_PERISLV_REG     ((HW_SPI_PERISLV_REG_Type*)   0xD0007000)\n
    echo HW_SPI_PERISLV1_REG    ((HW_SPI_PERISLV_REG_Type*)   0xD0007400)\n
    echo HW_SBUS_DMAC_REG       ((HW_SBUS_DMAC_REG_Type*)     0xD8000000)\n
    echo HW_DMAC1_REG           ((HW_DMAC1_REG_Type*)         0xD8000400)\n
    echo HW_BASE_DMAC_REG       ((HW_DMAC_REG_Type*)          0xD8000000)\n
    echo HW_I2S_TRX_REG         ((HW_I2S_TRX_REG_Type*)       0xD0001000)\n\n

end

# input: List_t*
define dump_list_2

    set $pxList = $arg0
    set $pxListEnd = &($pxList->xListEnd)
	set $pListItem=$pxList->xListEnd.pxNext

	set $i = 0
    while $pListItem != $pxListEnd
        set $pxNext = $pListItem->pxNext

		# BLUE
		# echo \033[34m

		# CYAN
		echo \033[36m

		# MAGENTA
		# echo \033[35m
        p/x *(TCB_t*)$pListItem->pvOwner
		echo \033[0m

        set $pListItem = $pxNext
		set $i+=1
    end

	printf "Number of Item: %d\n\n", $i
end

# arg0: List_t  pointer
define dump_list

	set $pHeadListItem=((List_t*)$arg0)->pxIndex
	set $pCurListItem=$pHeadListItem

	echo \033[32m
	printf "Number of Tasks: %d\n\n", ((List_t*)$arg0)->uxNumberOfItems
	echo \033[0m

	if ((List_t*)$arg0)->uxNumberOfItems > 0
		while 1

			set $pTCB=((ListItem_t *)$pCurListItem)->pvOwner

			printf "TASK: %s at 0x%08x\n", ((TCB_t*)$pTCB)->pcTaskName, $pTCB
			printf "\n"

			set $pCurListItem=$pCurListItem->pxNext

			# get head item
			if ((List_t*)$pCurListItem) == $pHeadListItem
				loop_break
			end
		end
	end
end

define dump_freertos_tasks

	set $i=(sizeof(pxReadyTasksLists)/sizeof(pxReadyTasksLists[0]))-1

	while $i >= 0

		echo \033[33m
		printf "\n@@@ ReadyTasksLists Prior %d \n", $i
		echo \033[0m
		dump_list &pxReadyTasksLists[$i]

		set $i-=1
	end

	echo \033[33m
	printf "\n@@@ DelayedTaskList1 \n"
	echo \033[0m
	dump_list &xDelayedTaskList1

	echo \033[33m
	printf "\n@@@ DelayedTaskList2 \n"
	echo \033[0m
	dump_list &xDelayedTaskList2

	# Pending
	echo \033[33m
	printf "\n@@@ PendingReadyList \n"
	echo \033[0m
	dump_list &xPendingReadyList

	# Suspended
	echo \033[33m
	printf "\n@@@ SuspendedTaskList \n"
	echo \033[0m
	dump_list &xSuspendedTaskList

	echo \033[33m
	printf "\n@@@ OverflowDelayedTaskList \n"
	echo \033[0m
	dump_list pxOverflowDelayedTaskList

end

# input: Queue_t*
define dump_queue
    echo \033[36m
	set $CurQueue=$arg0
	p/x *(Queue_t*)$CurQueue
	echo \033[0m

	echo QData:\n

	set $Cnt = $CurQueue->uxLength * $CurQueue->uxItemSize
	printf "Queue buf size: %d\n\n", $Cnt

	# x/$Cntxw $CurQueue->pcHead

end


define dump_current_task
    printf "%s: 0x%x\n", ((TCB_t *)pxCurrentTCB)->pcTaskName, pxCurrentTCB
end


define dump_task_list
    set $tl=task_list
    while ($tl != 0)
        printf "%s: 0x%x\n", ((TCB_t *)*$tl)->pcTaskName, *$tl
        set $tl = *($tl+20)
    end
end

# input: EventGroup_t*
define print_event_group_handle
	p/x *(EventGroup_t*)$arg0
	echo \nxTasksWaitingForBits:\n
    dump_list_2 &((EventGroup_t*)$arg0)->xTasksWaitingForBits
end

# input: TCB_t*
define print_tcb
	echo \033[36m
	echo \nTCB:\n
	p/x *(TCB_t*)$arg0
	echo \033[0m
end

# define force_switch
#     # arg0: target TCB address
#     clear
#     hb vTaskSwitchContext
#     continue
#     finish
#     set pxCurrentTCB=$arg0
#
#     while (*(unsigned int *)$pc != 0x4000064)
#         si
#     end
#
#     si
#     bt
# end






















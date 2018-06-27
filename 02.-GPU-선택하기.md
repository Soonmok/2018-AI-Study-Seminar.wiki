두 개이상의 GPU가 있는 시스템의 경우 

사용자별로 GPU를 설정해주면, 다수의 이용자가 동시에 작업이 가능합니다. 

https://stackoverflow.com/questions/37893755/tensorflow-set-cuda-visible-devices-within-jupyter

~/.profile 파일에 다음 라인 중에 하나를 추가하시면 됩니다.

<pre>
# (옵션1) 아래의 라인 추가 : 사용자 그룹 1
export CUDA_DEVICE_ORDER=PCI_BUS_ID
export CUDA_VISIBLE_DEVICES=0

# (옵션2) 아래의 라인 추가 : 사용자 그룹 2
export CUDA_DEVICE_ORDER=PCI_BUS_ID
export CUDA_VISIBLE_DEVICES=1

# (옵션3) 아래의 라인 추가 : 모든 GPU를 다 보고 싶을 경우
export CUDA_DEVICE_ORDER=PCI_BUS_ID
export CUDA_VISIBLE_DEVICES=0,1
<\pre>

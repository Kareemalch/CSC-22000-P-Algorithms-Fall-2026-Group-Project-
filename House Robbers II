class Solution:
    def rob(self, nums: list[int]) -> int:
        total = 0
        if len(nums) == 1:
            return nums[0]
        def rob_linear(houses: list[int]):
            prev_max = 0
            curr_max = 0
            for money in houses:
                temp = curr_max
                curr_max = max(prev_max + money, curr_max)
                prev_max = temp
            return curr_max
        return max(rob_linear(nums[:-1]), rob_linear(nums[1:]))

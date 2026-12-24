<script setup lang="ts">
import { computed, ref, watch } from 'vue';
import { InputNumber, Select, SelectButton } from 'primevue';
import { useI18n } from 'vue-i18n';

// v-model is the TTL in seconds; null means never expires.
const props = withDefaults(defineProps<{
    modelValue: number | null;
    compact?: boolean;
    idPrefix?: string;
}>(), {
    compact: false,
    idPrefix: 'ttl',
});

const emit = defineEmits<{
    'update:modelValue': [value: number | null];
}>();

const { t } = useI18n();
const HOUR = 3600;
const DAY = 24 * HOUR;
const MAX_SECONDS = 100 * 365 * DAY;

type Preset = { key: string, label: string, seconds: number };

const presets: Preset[] = [
    { key: '1h', label: '1 小时', seconds: HOUR },
    { key: '24h', label: '24 小时', seconds: DAY },
    { key: '7d', label: '7 天', seconds: 7 * DAY },
    { key: '30d', label: '30 天', seconds: 30 * DAY },
    { key: '90d', label: '90 天', seconds: 90 * DAY },
    { key: '180d', label: '180 天', seconds: 180 * DAY },
    { key: '365d', label: '365 天', seconds: 365 * DAY },
];

const mode = ref<string>('24h');
const customValue = ref<number>(1);
const customUnit = ref<'hours' | 'days'>('days');

const modeOptions = computed(() => {
    const options = presets.map(preset => ({
        key: preset.key,
        label: t(`web.network_detail.ttl_${preset.key}`),
    }));
    options.push({ key: 'custom', label: t('web.network_detail.ttl_custom') });
    options.push({ key: 'never', label: t('web.network_detail.ttl_never') });
    return options;
});

const selectOptions = computed(() => modeOptions.value.map(option => ({ label: option.label, value: option.key })));

const unitOptions = computed(() => [
    { label: t('web.network_detail.ttl_unit_hours'), value: 'hours' },
    { label: t('web.network_detail.ttl_unit_days'), value: 'days' },
]);

const syncFromModel = () => {
    const value = props.modelValue;
    if (value === null) {
        mode.value = 'never';
        return;
    }
    const preset = presets.find(entry => entry.seconds === value);
    if (preset) {
        mode.value = preset.key;
        return;
    }
    mode.value = 'custom';
    if (value % DAY === 0) {
        customUnit.value = 'days';
        customValue.value = value / DAY;
    } else {
        customUnit.value = 'hours';
        customValue.value = Math.max(1, Math.round(value / HOUR));
    }
};

watch(() => props.modelValue, syncFromModel, { immediate: true });

const unitSeconds = () => (customUnit.value === 'days' ? DAY : HOUR);

const customSeconds = computed(() => {
    if (customValue.value === null || customValue.value === undefined || Number.isNaN(customValue.value)) {
        return null;
    }
    return Math.round(customValue.value * unitSeconds());
});

const customInvalid = computed(() => {
    const seconds = customSeconds.value;
    return seconds !== null && (seconds < 1 || seconds > MAX_SECONDS);
});

const customMax = computed(() => (customUnit.value === 'days' ? 36500 : 24 * 36500));

const emitForMode = () => {
    if (mode.value === 'never') {
        emit('update:modelValue', null);
        return;
    }
    if (mode.value === 'custom') {
        if (customSeconds.value !== null && !customInvalid.value) {
            emit('update:modelValue', customSeconds.value);
        }
        return;
    }
    const preset = presets.find(entry => entry.key === mode.value);
    if (preset) {
        emit('update:modelValue', preset.seconds);
    }
};

const onModeChange = (value: string) => {
    mode.value = value;
    if (value === 'custom' && props.modelValue !== null) {
        if (props.modelValue % DAY === 0) {
            customUnit.value = 'days';
            customValue.value = props.modelValue / DAY;
        } else {
            customUnit.value = 'hours';
            customValue.value = Math.max(1, Math.round(props.modelValue / HOUR));
        }
    }
    emitForMode();
};

const clampCustom = (value: number | null): number => {
    const max = customMax.value;
    const numeric = value === null || value === undefined || Number.isNaN(value) ? 1 : value;
    return Math.min(Math.max(numeric, 1), max);
};

const onCustomValueChange = (value: number | null) => {
    customValue.value = clampCustom(value);
    onCustomChange();
};

const onUnitChange = (value: 'hours' | 'days') => {
    customUnit.value = value;
    customValue.value = clampCustom(customValue.value);
    onCustomChange();
};

const onCustomChange = () => {
    emitForMode();
};
</script>

<template>
    <div class="flex flex-col gap-2">
        <Select v-if="compact" :model-value="mode" :options="selectOptions" optionLabel="label" optionValue="value"
            :inputId="`${idPrefix}-mode`" size="small" @update:model-value="onModeChange" />
        <SelectButton v-else :model-value="mode" :options="modeOptions" optionLabel="label" optionValue="key"
            :allowEmpty="false" size="small" @update:model-value="onModeChange" />
        <div v-if="mode === 'custom'" class="flex items-center gap-2 flex-wrap">
            <InputNumber :model-value="customValue" :min="1" :max="customMax" :minFractionDigits="0"
                :maxFractionDigits="2" :inputId="`${idPrefix}-custom-value`" size="small" class="w-8rem"
                @update:model-value="onCustomValueChange" />
            <Select :model-value="customUnit" :options="unitOptions" optionLabel="label" optionValue="value"
                :inputId="`${idPrefix}-custom-unit`" size="small" class="w-7rem"
                @update:model-value="onUnitChange" />
            <span class="text-xs muted">{{ t('web.network_detail.ttl_custom_hint') }}</span>
        </div>
        <div v-if="mode === 'never'" class="text-xs text-500">{{ t('web.network_detail.ttl_never_hint') }}</div>
    </div>
</template>
